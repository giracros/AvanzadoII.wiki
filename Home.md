Welcome to the AvanzadoII wiki!

Se creo el siguiente Trigger:

`   set new.basico = ((new.diastrabajados * new.salariomensual) /30);
    set new.totaldevengado= (new.basico + new.auxiliodetransporte);
    set new.eps=(new.basico*0.04);
    set new.pension=(new.basico * 0.05);
    set new.totaldeducido=(new.eps + new.pension);
    set new.totaldevengado=(new.basico + new.auxiliodetransporte);
    set new.netopagado = (new.totaldevengado - new.totaldeducido);
    if (new.auxiliodetransporte<13789000)then
       set new.auxiliodetransporte=((77700 *new.diastrabajados)/30);
       else
       set new.auxiliodetransporte= 0;
    end if;
`