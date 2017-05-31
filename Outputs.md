### This page applies to release v2.0.9 and below

VCF output
----------

The VCF output file contains the following fields.

 Field  | Description
--------|----------------------------------------------------------------------------------
 CHROM  | Chromosome identifier.
 POS    | Coordinate of the base preceding the repeat.
 ID     | Repeat identifier from repeat specification file.
 REF    | Reference repeat sequence plus a flanking base.
 ALT    | List of repeat alleles in format `<STRn>` where n is the number of repeat units.
 QUAL   | Always `.`.
 FILTER | Always PASS.

These are followed by the INFO fields.

Field    | Description
---------|---------------------------------------------------------
 SVTYPE  | Always STR.
 END     | End position of the repeat in the reference.
 REF     | Number of repeat units spanned by the reference repeat.
 RL      | Reference length in bp.
 RU      | Repeat unit in the reference orientation.

And finally the genotype fields.

 Field | Description
:-----:|---------------------------------------------------------
 GT    | Genotype.
 SO    | Type of reads that support the allele; can be SPANNING, FLANKING, or INREPEAT meaning that the reads span, flank, or are fully contained in the repeat.
 SP    | Number of reads supporting the allele.
 CN    | Allele copy number.
 CI    | Confidence interval for CN.

For example, the following VCF file describes a sample with two C9orf72 repeat alleles. The first allele spans 2 repeat units while the second allele spans 350 repeat units. The repeat unit is GGCCCC (`RU` INFO field), so the sequence of the first allele is GGCCCCGGCCCC and the sequence of the second allele is GGCCCC x 350. The repeat spans three repeat units in the reference (`REF` INFO field). The length of the short allele was estimated from spanning reads (`SPANNING`) while the length of the expanded allele was estimated from in-repeat reads (`INREPEAT`). The confidence interval for the size of the expanded allele is (323,377).

```
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  LP6005616-DNA_A03
chr9    27573526        ALS     CGGCCCCGGCCCCGGCCCC     <STR2>,<STR350> .       PASS    SVTYPE=STR;END=27573544;REF=3;RL=18;RU=GGCCCC   GT:SO:SP:CN:CI  1/2:SPANNING/INREPEAT:19/460:2/350:./323-377
```

JSON output
-----------

Each repeat region is represented by a JSON object. Here is the list of names contained in each object and their description.

 - `RepeatId` a unique string identifier of the repeat region
 - `TargetRegion` 1-based coordinates of the repeat region in the reference, specified by `chrom:start-end`
 - `AnchoredIrrCount` the number of in-repeat reads anchored by their mates to the repeat region
 - `OffTargetRegionIrrCounts` an object consisting of region/count pairs. The count gives the number of in-repeat read pairs that were found in the corresponding region
 - `UnalignedIrrCount` the number in-repeat reads found in the unaligned section of the BAM/CRAM file
 - `IrrCount` the total number of identified in-repeat reads
 - `RepeatSizes` contains objects describing individual repeat alleles; each allele object provides the following information
   - `Size` the number of repeat units that the repeat spans
   - `Source` the type of reads that support the allele; can be `SPANNING`, `FLANKING`, or `INREPEAT`
   - `NumSupportingReads` the number of reads that support the allele
   - `CI` confidence interval for the `Size`; only provided for `FLANKING` and `INREPEAT` alleles

The log file
------------

The log file contains alignments of spanning and flanking reads and sequences of in-repeat reads.

The top-level keys are repeat region identifiers and the values correspond to repeat alleles. Each allele is described by `<READ_TYPE>_<SIZE>` where `READ_TYPE` can be `SPANNING`, `FLANKING`, or `INREPEAT` and `SIZE` is the size of the repeat in repeat units. For each allele estimated from spanning/flanking reads, the log file lists the name and the alignment of each spanning/flanking read respectively. The low quality bases are printed in lowercase. For `INREPEAT` alleles, the log file lists the sequences of in-repeat reads and, if appropriate, anchors. One of the records is labeled as `FLANKING`; it contains alignments of flanking reads that likely came from one of the `SPANNING` alleles.