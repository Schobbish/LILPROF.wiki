When copying and pasting code from the TI text editor, the negative sign will be ignored. And, when copy and pasting code from an external source to the TI text editor, minus signs will not be changed to negative signs. So, it's important to change these minus signs to negative signs in the TI text editor before running it on a calculator or committing edits. In the TI text editor, the actual negative sign will be the first item under Keypad.­­ 

# Where to put negative signs
Here you will find where negative signs are supposed to be in the code. The table gives line numbers, but keep in mind that the line numbers are very likely to change when you're working on the file. Line numbers correct as of commit `eda47a03654a549ae23cc4656df5a05a67349ecf`.

Line number | Context (lines denoted by `:`)|
----------- | ------- |
214 | `:End :-­1→E : :Lbl 5`
243 | `:9→E :If E=­-1 :Then`
281 | `:Then :E*-1→E :Output(4,3," ")`