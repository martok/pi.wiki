_oder: Wie rechnet Pi?_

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
Nach dem Parsen wird der Ausdruck in einem Baum von Ausdrücken dargestellt. Jeder Knoten besteht dabei aus:
    
    LHS: Linke Seite
    RHS: Rechte Seite
    Eigenschaften

Implementiert ist das ganze über Interfaces, um Referenzzählung zu bekommen.
Dieses Interface wird dann von Klassen implementiert, die in der Konstante `Expressions` definiert sind. Per Konvention fangen
alle Klassennamen die IExpression implementieren mit `TE_` an.

IExpression definiert eine Funktion `Evaluate(Context: TContext)`, welche die Expression in einem bestimmten Kontext ausführt und
das Ergebnis als IValue zurückgibt.

Kontexte: TContext
------------------
Kontexte sind als einzige Klasse nicht als Interface implementiert, da sie immer als genau eine verkettete Liste existiert. Unterste Ebene ist der "Constants"-Kontext, der von weiteren überlagert werden kann. Die jeweils oberste Ebene ist der Ankerpunkt. Unter Anderem können auch in Funktionen private Kontexte erstellt werden, um z.B. Parameter für Expressions verändern zu können. Dazu existiert auch die Eigenschaft `Silent`, die die "Reassigned Variable"-Meldungen unterdrückt sowie eine Funktion "Bake", welche eine statische Kopie aller Variablen des Kontexts und der übergeordneten Variablen erstellt.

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
Dazu sind Funktionen in sogenannten Packages organisiert.

Jedes Package ist eine Klasse, die von TFunctionPackage abgeleitet ist. Der Name spielt eigentlich keine Rolle, per Konvention
wird jedoch das Schema `TPackageXxxxx` verwendet. In späteren Versionen könnte darüber die Unterscheidung von Funktionen aus verschiedenen
Packages erfolgen.
Alle Funktionen (eigentlich Class Functions), die im *published*-Abschnitt dieser Klassen definiert sind, sind aufrufbar.
Dazu müssen sie einem besonderen Namensschema folgen:

    name_N      (Context: TContext; args: TExprList)
    name_N_opt  (Context: TContext; args: TExprList; Options: TDynamicArguments)
      name - Name, wie die Funktion aufgerufen wird. Nicht Case-Sensitiv, aber per Konvention CamelCase
      N    - Anzahl der erwarteten Üarameter. Postive Zahl oder `N` für beliebig viele
      opt  - Endet der Name auf `_opt`, werden alle Assignments die nach der Anzahl der erwarteten
             Parameter kommen (also Arguments, die der Form Name=Wert entsprechen) im Options-Satz abgelegt
         
Damit ein Package verfügbar ist, muss es (üblicherweise im `Initialization`-Abschnitt) registriert werden:
   
    initialization
      TFunctionPackage.RegisterPackage(KlassenName);
    
    
Beispiel
--------
Eine Funktion, die nur ihren Parameter zurückgibt, könnte so aussehen:

    class function TPackageFoo.Test_1(Context: TContext; args: TExprList): IValue;
    begin
      Result:= args[0].Evaluate(Context);
    end;

Erweitert auf das Addieren von 42:

    class function TPackageFoo.Test_1(Context: TContext; args: TExprList): IValue;
    var
      Num: Number;
    begin
      Num:= args[0].Evaluate(Context).GetNumber;
      Result:= TValue.Create(Num + 42);
    end;

Erweitert um das Einstellbarmachen der Zahl über eine Option `ValueToAdd`:

    class function TPackageFoo.Test_1_opt(Context: TContext; args: TExprList; Options: TDynamicArguments): IValue;
    var
      Num, D: Number;
    begin
      Num:= args[0].Evaluate(Context).GetNumber;
      if Options.IsSet('ValueToAdd') then
        D:= Options.Value['ValueToAdd'].GetNumber
      else
        D:= 42;
      Result:= TValue.Create(Num + D);
    end;


