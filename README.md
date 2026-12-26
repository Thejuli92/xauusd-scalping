# xauusd-scalping# XAUUSD Scalper (MT5)

Expert Advisor de scalping para oro (XAUUSD) en M5.

> Uso educativo. No es asesoría financiera y no garantiza ganancias.

## Estrategia
- Tendencia: EMA 50 frente a EMA 200.
- Entrada: el RSI(7) sale de sobreventa (compra) o de sobrecompra (venta).
- Salida: SL 1.5 x ATR y TP 2 x ATR.

## Gestión de riesgo
- 0.25 % por operación, máximo 6 operaciones al día, una posición a la vez.
- Cierra y deja de operar al perder 2 % en el día o 6 % en total.
- Filtros de horario y spread. Cuentas reales bloqueadas por defecto.

## Instalación
1. En MT5: Archivo > Abrir carpeta de datos > `MQL5/Experts`.
2. Copia `Experts/XAUUSD_Scalper.mq5`.
3. Compila en MetaEditor (F7).
4. Arrástralo al gráfico de XAUUSD y activa Algo Trading.

Antes de usarlo, sigue [docs/pruebas.md](docs/pruebas.md).
