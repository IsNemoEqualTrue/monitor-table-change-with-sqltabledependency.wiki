This page reports all contributions done in resolving issues. Thank to everyone for your help and support.

With sincerity,

_Christian Del Bianco_

## Info
David Green reported me that he was able to make SqlTableDependency works on databases that were created before SQL 2008 R2 by running the following command:

`ALTER AUTHORIZATION ON DATABASE::(database name here) TO sa;`

As i do not have any SQL server instance lower then < 2008 R2, was not possible for me to test.

## Improvements and Issues resolutions
For having found detecting the bug https://github.com/christiandelbianco/monitor-table-change-with-sqltabledependency/issues/170 and suggesting me how to fix it, thanks to Paul Cashmore, Head of Development and Slater and Gordon Group (a law firm).
***
For code improvement https://github.com/christiandelbianco/monitor-table-change-with-sqltabledependency/pull/63 thanks to Florian Gerlinghoff (https://github.com/Flogex)
***
For resolution of https://tabledependency.codeplex.com/workitem/22 thanks to Scott Elgram, Senior Software Engineer at DealerSocket, Inc and Pavlo Leheta, <pavlo.leheta@gmail.com>
***
For resolution of https://tabledependency.codeplex.com/workitem/27 thanks to Joseph Pontani, Senior Software Engineer at Tech Dynamism
***
For resolution of https://tabledependency.codeplex.com/workitem/48 thanks to Antonino Parisi, Senior Software Engineer at M.I.S. Ltd <tabman83@gmail.com>. He was able to discover cause of this difficult problem, leading me to find the solution. Thanks again Antonino!
***
For resolution of https://tabledependency.codeplex.com/workitem/46 thanks to Darek Danielewski, Codescoler. Twitter: @Dydek, Public profile: https://www.linkedin.com/in/ddanielewski. He was able to discover the cause a difficult problem and also supply a solution. Thank Darek!
***
For resolution of https://tabledependency.codeplex.com/workitem/57 thanks to Praxmarer Martin, <ma_praxmarer@hotmail.com>
He found by himself the correct solution of this issue.
***
For .NET CORE migration special thanks to Andrea Luciano Ninni, https://www.linkedin.com/in/andrea-luciano-ninni-25713010b/. He started the migration to CORE, finding all compatibility issues and suggesting me how to overcome all. Anyone using SqlTableDependency CORE edition, must be thankful to Andrea.
***
For resolution of https://tabledependency.codeplex.com/workitem/72 thanks to Francesco Capaldi, Senior Software Developer @ Apiweb s.r.l. <f.capaldi@apiweb.info>
***
For resolution of https://github.com/christiandelbianco/monitor-table-change-with-sqltabledependency/issues/75 thank you very much to [Francois Botha](https://github.com/igitur) able to find and solve this issue.
