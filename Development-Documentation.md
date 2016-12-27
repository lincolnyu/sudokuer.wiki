This Sudoku solver utilizes (Algorithm X)[http://en.m.wikipedia.org/wiki/Algorithm_X] implemented using (Dancing Links)[http://en.m.wikipedia.org/wiki/Dancing_links] invented by (Donald Knuth)[http://en.m.wikipedia.org/wiki/Donald_Knuth]. This functionality is provided by the (QSharp)[qsharp.codeplex.com] library as a generic module.
For more information, the related Wikipedia articles give a very good read.

And it converts the Sudoku solving problem into its corresponding exact cover problem which is basically composed of row, column and block as three dimensions in forming the elements for the transformed problem and each cell filling corresponds to a set of such elements.

For example, for a 3x3 Sudoku, the cell at 5th row and 2nd column (2nd block) being filled with number 7 will be represented by set { (R5, 7), (C2, 7), (B2, 7), (R5, C2) } which covers the space with its 4 elements mutually exclusive with any other sets that contain any of these elements.

For Chinese readers, there are articles in Chinese such as this (blog post on cnblogs)[http://www.cnblogs.com/grenet/p/3163550.html], elaborating Dancing Links and related implementations and optimizations, however the validity of it is yet to be verified.

Interestingly, soon after the initial release of this solver, the prime minister of Singapore Lee Hsien Loong (announced on facebook a Sudoku solver)[https://www.facebook.com/leehsienloong/photos/a.344710778924968.83425.125845680811480/905828379479869/] as the last program he wrote years ago. It's definitely worthwhile to check out.