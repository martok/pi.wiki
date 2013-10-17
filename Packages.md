Jedes Package ist eine Klasse, die von TFunctionPackage abgeleitet ist. Der Name spielt eigentlich keine Rolle, per Konvention wird jedoch das Schema `TPackageXxxxx` verwendet. In späteren Versionen könnte darüber die Unterscheidung von Funktionen aus verschiedenen Packages erfolgen.
Alle Funktionen, die im *published*-Abschnitt dieser Klassen definiert sind, sind aufrufbar.
Dazu müssen sie einem besonderen Namensschema folgen:

    name_N      (Context: IContext; args: TExprList)
    name_N_opt  (Context: IContext; args: TExprList; Options: TDynamicArguments)
      name - Name, wie die Funktion aufgerufen wird. Nicht Case-Sensitiv, aber per Konvention CamelCase
      N    - Anzahl der erwarteten Üarameter. Postive Zahl oder `N` für beliebig viele
      opt  - Endet der Name auf `_opt`, werden alle Assignments die nach der Anzahl der erwarteten
             Parameter kommen (also Arguments, die der Form Name=Wert entsprechen) im Options-Satz abgelegt
         
Damit ein Package verfügbar ist, muss es bei der Kernelinstanz registriert werden:

    kernel.RegisterPackage(TPackageTrig.Create);

### Beispiel
Eine Funktion, die nur ihren Parameter evaluiert und zurückgibt, könnte so aussehen:

    class function TPackageFoo.Test_1(Context: IContext; args: TExprList): IExpression;
    begin
      Result:= args[0].Evaluate(Context);
    end;

Erweitert auf das Addieren von 42:

    class function TPackageFoo.Test_1(Context: IContext; args: TExprList): IExpression;
    var
      Num: Number;
    begin
      if EvaluateToNumber(Context, args[0], num) then
        Result:= TValueNumber.Create(Num + 42);
    end;

Erweitert um das Einstellbarmachen der Zahl über eine Option `ValueToAdd`:

    class function TPackageFoo.Test_1_opt(Context: TContext; args: TExprList; Options: TDynamicArguments): IExpression;
    var
      Num, D: Number;
    begin
      if EvaluateToNumber(Context, args[0], num) then begin
        D:= EvaluateToNumber(Context, Options.GetDefault('ValueToAdd', TValueNumber.Create(42)));
        Result:= TValueNumber.Create(Num + D);
      end;
    end;


