# PMS
Resolver con PMS. En la estación de trenes hay una terminal de SUBE que debe ser usada por P personas de acuerdo con el orden de llegada. Cuando la persona accede a la terminal, la usa y luego se retira para dejar al siguiente.
Nota: cada Persona una sólo una vez la terminal.
```csharp
Process Admin
{
	bool libre = true;
	
	do Persona[*]?PedirTerminal(idP) ->
	{
		if (libre)
		{
			Persona[idP]!Acceso();
			libre = false;
		}
		else
			q.Push(idP);
	}
	[] Persona[*]?LiberarTerminal() ->
	{
		if (not q.IsEmpty())
		{
			q.Pop(idP);
			Persona[idP]!Acceso();
		}
		else
			libre = true;
	}
}

Process Persona[id 1..P]
{
	Admin!PedirTerminal(id);
	Admin?Acceso();
	// usar terminal
	Admin!LiberarTerminal();
}
```