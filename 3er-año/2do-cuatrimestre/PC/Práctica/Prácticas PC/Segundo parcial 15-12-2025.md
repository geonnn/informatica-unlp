# PMA
En un estadio de fútbol se dará un recital al que asistirán P personas. Para ello, cada asistente debe retirar su entrada en la boletería del estadio presentando su DNI (cada persona retira una única entrada). Los asistentes son atendidos por orden de llegada por un empleado del club que atiende en la boletería. Implemente una solución al problema usando PMA, considerando que el empleado realiza tareas administrativas por 15 minutos cuando no hay asistentes para atender.
Notas: cada persona conoce su DNI mediante la función obtenerDNI(); existe la función obtenerEntrada(dni) que le retorna al empleado la entrada para el DNI provisto por argumento; existe la función realizarTareasAdmin() que representa las tareas administrativas que el empleado realiza por 15 minutos.
```csharp
chan[P] CanalEntrada(Entrada);
chan Pedido(int, string);

Process Empleado
{
	int idP;
	string dni;
	Entrada e;
	
	if (not empty(Pedido))
	{
		receive Pedido(idP, dni);
		e = ObtenerEntrada(dni);
		send CanalEntrada[idP](e);
	}
	else
		RealizarTareasAdmin();
}

Process Persona[id 1..P]
{
	string dni = ObtenerDni();
	
	send Pedido(id, dni);
	receive CanalEntrada[id](e);
}
```
---
# PMS
En un estadio de fútbol se dará un recital al que asistirán P personas. Para ello, cada asistente debe retirar su entrada en alguna de las 5 boleterías del estadio presentando su DNI (cada persona retira una única entrada). Los asistentes son atendidos por orden de llegada por alguno de los 5 empleados del club (cada uno atiende una boletería). Implemente una solución usando PMS. Notas: maximizar la concurrencia. Cada persona conoce su DNI mediante la función obtenerDNI(); la función obtenerEntrada(dni) le retorna al empleado la entrada para el DNI provisto por argumento.
```csharp
Process Boleteria[id 1..5]
{
	int idP;
	string dni;
	Entrada entrada;
	
	while (true)
	{
		Coord!SigPedido(id);
		Coord?PedidoCliente(idP, dni);
		entrada = ObtenerEntrada(dni);
		Persona[idP]!RecibirEntrada(entrada);
	}
}

Process Coord
{
	int idP, idB;
	string dni;
	cola q;
	
	do Persona[*]?PedidoEntrada(id, dni) ->
		q.Push(idP, dni);
	[] not q.IsEmpty(); Boleteria[*]?SigPedido(idB) ->
	{
		q.Pop(idP, dni);
		Boleteria[idB]!PedidoCliente(idP, dni);
	}
}

Process Persona[id 1..P]
{
	Entrada entrada;
	
	string dni = ObtenerDni();
	Coord!PedidoEntrada(id, dni);
	Boleteria[*]?RecibirEntrada(entrada);
}
```