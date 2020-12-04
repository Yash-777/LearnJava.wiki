> [`Revert to this revision` and `Revert changes from this revision`](https://stackoverflow.com/a/22860652/5081877)

SVN branch version with V4 - Revert V3 and V2 changes and only include V1 and V4

Let's say you have these N successive commits: 1, 2, 3, and 4.

If you select commit 2 and choose "Revert to this revision", your working copy will contain the changes brought by commits 1 and 2. Commits 3 and 4 will be "canceled".

If you select commit 2 and choose "Revert changes from this revision", your working copy will contain the changes brought by commits 1, 3, and 4. Commit 2 will be "canceled", or rather, played in reverse on the top of commit 4: if a line was added, it will be removed. If a line was removed, it will be readded.

```
r15740
V3 Commit message
---------------------
r15734
V3 Commit message
---------------------

Command: Merging revisions 15734-15733,15740-15739 of 
   https://subversion.intranet.uniper.energy/svn/NEON/branches/V11.12.4-Consolidation@HEAD 
into
   C:\Yash\Workplace SVN Branches\V11.12.4\CodeBase, ignoring ancestry  
Reverse merging 15740: C:\Yash\Workplace SVN Branches\V11.12.4\CodeBase  
Updated: C:\Yash\Workplace SVN Branches\V11.12.4\CodeBase\...\database\event\CR123EventReport.java  
Updated: C:\Yash\Workplace SVN Branches\V11.12.4\CodeBase\...\Reports.java  
Updated: C:\Yash\Workplace SVN Branches\V11.12.4\CodeBase\...\database\event\EventController.java  
Updated: C:\Yash\Workplace SVN Branches\V11.12.4\CodeBase\...\database\event\JobEventExecutor.java  
Deleted: C:\Yash\Workplace SVN Branches\V11.12.4\CodeBase\...\database\event\CR123EventReport.java  
: C:\Yash\Workplace SVN Branches\V11.12.4\CodeBase  
Completed!:
``` 