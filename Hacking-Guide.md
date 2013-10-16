_oder: Wie rechnet Pi?_

Umgebung
--------
Um den Kernel von Pi (also Tau) verwenden zu können, muss lediglich eine Instanz von TMathSystem erstellt und eingerichtet zu werden. Dazu sind mehrere Dinge notwendig: eine Instanz von [IOutputProvider](IOutputProvider), welcher die Ausgaben erhält, der Kernel selbst sowie [Packages](Packages), welche Funktionen zur verfügung stellen.

### Einfaches Beispiel
    fOutput:= TOutputStdOut.Create;
    MathS:= TMathSystem.Create(fOutput);
    with MathS do begin
      RegisterPackage(TPackageTrig.Create);
      RegisterPackage(TPackageElementary.Create);
      RegisterPackage(TPackageNumerical.Create);
      // ...
    end;


Ablauf
------
Zum Ausführen eines Befehls sind mehrere Schritte notwendig, alle passieren in TMathSystem:
 *  Run(string):
    Ruft Eval() auf und gibt das Ergebnis aus
 *  Eval(string):
    Ruft Parse() auf, prüft die Expression auf Verwendbarkeit und führt sie aus
    "Verwendbarkeit" bedeutet, dass die Context-Verändernden Funktionen new() und drop() nur auf oberster
    Ebene stehen dürfen.
 *  Parse(string):
    Implementiert einen 3-Schritt-Parser.
    1.  Tokenize. Der Eingabestring wird in Tokens zerlegt (Operator, Zahl, String, Funktionsaufruf,
        (runde/eckige/geschweifte)Klammer auf, (runde/eckige/geschweifte)Klammer zu)
    2.  Fold. Erzeugt aus nebeneinander liegenden Elementen den Expression-Baum, indem Operatoren, Parameter etc eingesammelt werden
    3.  CheckResult. Prüft, ob nur noch genau ein Token übrig ist - nämlich das Wurzelelement des Expression-Baums.


Expressions: IExpression
------------------------
Nach dem Parsen wird der Ausdruck in einem Baum von Ausdrücken dargestellt. Jeder Knoten besitzt eine Liste von Argumenten, welche Unterknoten darstellen. Dazu werden weitere Interfaces implementiert, welche die konkrete Art des Knotens festlegen.
Es existieren folgende Interfaces: ISymbolReference (Symbolische Referenzen, also Variablennamen), IFunctionCall (Funktionsaufrufe), IExpressionAtom (Atomare ausdrücke, also Werte).

IExpression definiert eine Funktion `Evaluate(Context: TContext)`, welche die Expression in einem bestimmten Kontext ausführt und das Ergebnis als neue Expression zurückgibt. Expressions sind immer "immutable", also nicht veränderbar. Soll etwas modifiziert werden, muss eine neue Expression erzeugt werden, Unterknoten können aber dank Referenzzählung wiederverwendet werden.

Kontexte: IContext
------------------
Kontexte stellen eine Umgebung für die Auswertung dar. Sie sind über das Interface IContext implementiert. Unterste Ebene ist der "Constants"-Kontext, der von weiteren überlagert werden kann. Die jeweils oberste Ebene ist der Ankerpunkt. Unter Anderem können auch in Funktionen private Kontexte erstellt werden, um z.B. Parameter für Expressions verändern zu können. Dazu existiert auch die Eigenschaft `Silent`, die die "Reassigned Variable"-Meldungen unterdrückt sowie eine Funktion "Bake", welche eine statische Kopie aller Variablen des Kontexts und der übergeordneten Variablen erstellt.

    ctx:= TContext.Create(Context.System, Context);
    try
      ctx.Silent:= true;
      //mit dem Kontext arbeiten, z.B. ctx.Define, expression.Evaluate(ctx) usw.
    finally
      FreeAndNil(ctx);
    end;

Werte: IValue
-------------
IValue ist ein Objekt welches ähnlich wie Variant verschiedene Datentypen enthalten kann, allerdings zugeschnitten auf die Datentypen,
die hier benötigt werden: Undefined, String, Number, Null.
Konvertierung passiert in passenden Get/Set-Funktionen.

Erweitert wird IValue durch:
IValueList - Listen, kann auf Elemente zugreifen und hat eine Länge
IValueObject - zeigt auf ein TObject und übernimmt dessen Speicherverwaltung
IStringConvertible - alles, was sich selbst als String formatieren kann. StringForm für den ?-Operator und die Liste, OutputForm für Ausgabe im Logfenster

Rückgabewerte sind immer vom Typ IValue, auch wenn das Objekt ggf. weitere Interfaces implementiert.


Funktionen: TE_FunctionCall & TFunctionPackage
----------------------------------------------
Alle Funktionen (also Ausdrücke der Form `foo(parameter)`) werden vom Parser als `TE_FunctionCall` abgelegt.
`TE_FunctionCall` kümmert sich selbst darum, die Argumente zusammenzusuchen und die richtige Funktion im Code aufzurufen.
Dazu sind Funktionen in sogenannten [Packages](Packages) organisiert.
