IOutputProvider ist ein allgemeines Interface für die Ausgabe von Ergebnissen durch den Kernel.

Es gibt mehrere Standardimplementationen:
  * uMathOutputRichEdit.TOutputRichEdit: Ausgabe in ein (vorher erstelltes) TRichEdit mit farbiger Hervorhebung etc.
  * uMathOutputStdout.TOutputStdOut: Ausgabe auf die Standardausgabe (Konsole)