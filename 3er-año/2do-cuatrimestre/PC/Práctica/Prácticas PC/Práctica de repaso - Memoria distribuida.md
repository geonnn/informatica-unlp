# Pasaje de mensajes
## 1. En una oficina existen 100 empleados que envían documentos para imprimir en 5 impresoras compartidas. Los pedidos de impresión son procesados por orden de llegada y se asignan a la primera impresora que se encuentre libre.
### a) Implemente un programa que permita resolver el problema anterior usando PMA.
```csharp
chan colaImpresión(Documento);

Process Impresora[id 1..5]
{
	Documento doc;
	
	while (true)
	{
		receive colaImpresión(doc);
		Imprimir(doc);
	}
}

Process Empleado[id 1..100]
{
	Documento doc;
	
	while (true)
	{
		doc = GenerarDocumento();
		send colaImpresión(doc);
	}
	
}
```
### b) Resuelva el mismo problema anterior pero ahora usando PMS.
```csharp
Process Impresora[id 1..5]
{
	while (true)
	{
		Coordinador!ImpresoraLibre(id);
		Coordinador?Imprimir(doc);
		Imprimir(doc);
	}
}

Process Coordinador
{
	Documento doc;
	cola q;
	int idI;
	
	do Empleado[*]?PedidoImpresión(doc) ->
		q.Push(doc);
	[] not q.IsEmpty(); Impresora[*]?ImpresoraLibre(idI) ->
	{
		doc = q.Pop();
		Impresora[idI]!Imprimir(doc);
	}
}

Process Empleado[id 1..100]
{
	Documento doc;
	
	while (true)
	{
		doc = GenerarDocumento();
		Coordinador!PedidoImpresión(doc);
	}
}
```
## 2. Resolver el siguiente problema con PMS. En la estación de trenes hay una terminal de SUBE que debe ser usada por P personas de acuerdo con el orden de llegada. Cuando la persona accede a la terminal, la usa y luego se retira para dejar al siguiente. Nota: cada Persona usa sólo una vez la terminal.
```csharp
Process Admin
{
	bool libre = true;
	int idP;
	cola q;
	
	while (true)
	{
		if Persona[*]?PedirTerminal(idP) ->
		{
			if (libre)
			{
				Persona[idP]!AccesoTerminal();
				libre = false;
			}
			else
				q.Push(idP);		
		}
		[] Persona[*]?LiberarTerminal() ->
		{
			if (q.IsEmpty())
				libre = true;
			else
			{
				idP = q.Pop();
				Persona[idP]!AccesoTerminal();
			}
		}
		end if;
	}
}

Process Persona[id 1..P]
{
	Admin!PedirTerminal(id);
	Admin?AccesoTerminal();
	UsarTerminal();
	Admin!LiberarTerminal();
}
```
## 3. Resolver el siguiente problema con PMA. En un negocio de cobros digitales hay P personas que deben pasar por la única caja de cobros para realizar el pago de sus boletas. Las personas son atendidas de acuerdo con el orden de llegada, teniendo prioridad aquellos que deben pagar menos de 5 boletas de los que pagan más. Adicionalmente, las personas embarazadas tienen prioridad sobre los dos casos anteriores. Las personas entregan sus boletas al cajero y el dinero de pago; el cajero les devuelve el vuelto y los recibos de pago.
```csharp
chan Embarazada(Boleta[], decimal, int);
chan MenosDe5Boletas(Boletas[], decimal, int);
chan SinPrioridad(Boletas[], decimal, int);

chan[P] VueltoYRecibo(decimal, Recibo);
chan Aviso();

Process Caja
{
	int idP;
	Boleta[] boletas;
	decimal dinero;
	decimal vuelto;
	Recibo r;
	
	while (true)
	{
		receive Aviso();
		
		if (not empty(Embarazada)) ->
			receive Embarazada(boletas, dinero, idP);
		[] (empty(Embarazada) and not empty(MenosDe5Boletas)) ->
			receive MenosDe5Boletas(boletas, dinero, idP);
		[] (empty(Embarazada) and empty(MenosDe5Boletas) and not empty(SinPrioridad)) ->
			receive SinPrioridad(boletas, dinero, idP);
		end if;
		
		ProcesarPago(boletas, dinero, vuelto, recibo);
		
		send VueltoYRecibo[idP](vuelto, recibo);
	}
}

Process Persona[id 1..P]
{
	Boletas[] boletas = ObtenerBoletas();
	decimal dinero = ObtenerDinero();
	decimal vuelto;
	Recibo r;
	
	if (SoyPersonaEmbarazada())
		send Embarazada(boletas, dinero, id);
	else if (boletas.Count < 5)
		send MenosDe5Boletas(boletas, dinero, id);
	else
		send SinPrioridad(boletas, dinero, id);
		
	send Aviso();
	
	receive VueltoYRecibo[id](vuelto, recibo);
}
```
---
# Ada
## 1. Resolver el siguiente problema. La página web del Banco Central exhibe las diferentes cotizaciones del dólar oficial de 20 bancos del país, tanto para la compra como para la venta. Existe una tarea programada que se ocupa de actualizar la página en forma periódica y para ello consulta la cotización de cada uno de los 20 bancos. Cada banco dispone de una API, cuya única función es procesar las solicitudes de aplicaciones externas. La tarea programada consulta de a una API por vez, esperando a lo sumo 5 segundos por su respuesta. Si pasado ese tiempo no respondió, entonces se mostrará vacía la información de ese banco.
```vhdl
PROCEDURE BC is
	
	TASK Central;
	
	TASK TYPE ApiBanco IS
		ENTRY Consulta(c: OUT real; v: OUT real);
	END ApiBanco;
	
	arrApisBancos: ARRAY(1..20) OF ApiBanco;
	
	TASK BODY Central IS
		compra, venta: real;
	BEGIN
		loop
			for i in 1..20 loop
				SELECT
					arrApisBancos(i).Consulta(compra, venta);
					ActualizarPagina(i, compra, venta);
				OR DELAY 5.0
					MostrarVacio(i);
				END SELECT;
			end loop;
			
			DELAY (60.0*60.0*24.0); -- consulta todas las apis una vez por día.
			
		end loop;
	END Central;
	
	TASK BODY ApiBanco IS
	BEGIN
		loop
			ACCEPT Consulta(c: OUT real; v: OUT real) do
				c := ObtenerValorCompra;
				v := ObtenerValorVenta;
			END Consulta;
		end loop;
	END ApiBanco;
	
BEGIN
	null;
END BC;
```

## 2. Resolver el siguiente problema. En un negocio de cobros digitales hay P personas que deben pasar por la única caja de cobros para realizar el pago de sus boletas. Las personas son atendidas de acuerdo con el orden de llegada, teniendo prioridad aquellos que deben pagar menos de 5 boletas de los que pagan más. Adicionalmente, las personas ancianas tienen prioridad sobre los dos casos anteriores. Las personas entregan sus boletas al cajero y el dinero de pago; el cajero les devuelve el vuelto y los recibos de pago.
```vhdl
PROCEDURE CobrosDigitales IS
	
	TASK Caja IS
		ENTRY Anciana(b: IN Boletas; d: IN real; v: OUT real; r: OUT Recibo);
		ENTRY MenosDe5(b: IN Boletas; d: IN real; v: OUT real; r: OUT Recibo);
		ENTRY SinPrioridad(b: IN Boletas; d: IN real; v: OUT real; r: OUT Recibo);
	END Caja;
	
	TASK TYPE Persona;
	
	arrPersonas: ARRAY(1..P) OF Persona;
	
	TASK BODY Caja IS
	BEGIN
		loop
			SELECT
				ACCEPT Anciana(b: IN Boletas; d: IN real; v: OUT real; r: OUT Recibo) do
					ProcesarPago(b, d, v, r); -- ProcesarPago toma boletas y dinero y saca el vuelto y el recibo por parámetros de salida en v y r.
				END Anciana;
			OR WHEN (Anciana'count = 0) =>
				ACCEPT MenosDe5(b: IN Boletas; d: IN real; v: OUT real; r: OUT Recibo) do
					ProcesarPago(b, d, v, r);
				END MenosDe5;
			OR WHEN (Anciana'count = 0 AND MenosDe5'count = 0) =>
				ACCEPT SinPrioridad(b: IN Boletas; d: IN real; v: OUT real; r: OUT Recibo) do
					ProcesarPago(b, d, v, r);
				END SinPrioridad;
			END SELECT;
		end loop;
	END Caja;
	
	TASK BODY Persona IS
		boletas: Boletas;
		dinero: real;
		vuelto: real;
		recibo: Recibo;
	BEGIN
		boletas := ObtenerBoletas;
		dinero := ObtenerDinero(boletas);
		if (EsAnciana) then
			Caja.Anciana(boletas, dinero, vuelto, recibo);
		elsif (boletas.Count < 5) then
			Caja.MenosDe5(boletas, dinero, vuelto, recibo);
		else
			Caja.SinPrioridad(boletas, dinero, vuelto, recibo);
		end if;
	END Persona;
	
BEGIN
	null;
END CobrosDigitales;
```
## 3. Resolver el siguiente problema. La oficina central de una empresa de venta de indumentaria debe calcular cuántas veces fue vendido cada uno de los artículos de su catálogo. La empresa se compone de 100 sucursales y cada una de ellas maneja su propia base de datos de ventas. La oficina central cuenta con una herramienta que funciona de la siguiente manera: ante la consulta realizada para un artículo determinado, la herramienta envía el identificador del artículo a las sucursales, para que cada una calcule cuántas veces fue vendido en ella. Al final del procesamiento, la herramienta debe conocer cuántas veces fue vendido en total, considerando todas las sucursales. Cuando ha terminado de procesar un artículo comienza con el siguiente (suponga que la herramienta tiene una función generarArtículo() que retorna el siguiente ID a consultar).  Nota: maximizar la concurrencia. Existe una función ObtenerVentas(ID) que retorna la cantidad de veces que fue vendido el artículo con identificador ID en la base de la sucursal que la llama.
```vhdl
PROCEDURE Indumentaria IS
	
	TASK Central IS
		ENTRY PedidoArt(a: OUT integer);
		ENTRY ResultadoArt(v: IN integer);
		ENTRY Barrera;
	END Central;
		
	TASK TYPE Sucursal;
	
	arrSucursales: ARRAY(1..100) OF Sucursal;
	
	TASK BODY Central IS
		idA: integer;
		cantVentas: integer;
	BEGIN
		idA := GenerarArticulo;
		
		while (idA <> -1) loop
			
			cantVentas := 0;
			for i in 1..(100*2) loop
				SELECT
					ACCEPT PedidoArt(a: OUT integer) do
						a := idA;
					END PedidoArt;
				OR
					ACCEPT ResultadoArt(v: IN integer) do
						cantVentas := cantVentas + v;
					END ResultadoArt;
				END SELECT;
			end loop;
			
			AlmacenarResultado(idA, cantVentas);
			
			idA := GenerarArticulo;
			
			for i in 1..100 loop
				ACCEPT Barrera;
			end loop;
			
		end loop;
		
		for i in 1..100 loop
			ACCEPT PedidoArt(a: OUT integer) do
				a := -1;
			END PedidoArt;
		end loop;
	END Central;
	
	TASK BODY Sucursal IS
		idA: integer;
		ventas: integer;
	BEGIN
		Central.PedidoArt(idA);
		while (idA <> -1) loop
			ventas := ObtenerVentas(idA);
			Central.ResultadoArt(ventas);
			Central.Barrera;
			Central.PedidoArt(idA);
		end loop;
	END Sucursal;
	
BEGIN
	null;
END Indumentaria;
```