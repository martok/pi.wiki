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
    
    
### Beispiel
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


