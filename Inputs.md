### This page applies to release v2.0.9 and below

Repeat specification files
--------------------------

Repeat specification files define repeat regions for Expansion Hunter to
analyze. Each repeat specification file is a JSON file containing a single 
object that consists of name/value pairs.

| Field            | Description                                                                               |
|------------------|-------------------------------------------------------------------------------------------|
| RepeatId         | A unique string identifier of the repeat region.                                          |
| RepeatUnit       | The repeat unit (in reference orientation) that the repeat is comprised of.               |
| CommonUnit       | If true, only anchored IRRs are used to estimate the long repeat sizes* (Default: false). |
| TargetRegion     | 1-based coordinates of the repeat region in the reference, specified as `chrom:start-end`.|
| OffTargetRegions | An array of off-target regions.                                                           |

\* Should be set to true if repeats longer than the read length and having the same repeat unit are expected to occur elsewhere in the genome.