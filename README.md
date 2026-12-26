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

Antes de usarlo, sigue [docs/pruebas.md](docs/pruebas.# Pruebas antes de operar

1. Probador de estrategias: "Cada tick basado en ticks reales", mínimo 2 años, con comisión.
2. Ajusta `InpStartHour`, `InpEndHour` y `InpMaxSpreadPoints` a tu bróker (hora del servidor y dígitos del oro).
3. Optimiza en un periodo y valida en otro distinto.
4. Demo durante al menos 4 semanas.

## Cuentas de fondeo
- Confirma que la firma permite EAs y scalping, y revisa reglas de noticias y duración mínima.
- Ajusta los límites por debajo de los de la firma, según cómo calcule el drawdown y la hora de reinicio.
- El EA no tiene filtro de noticias.
- Los límites pueden superarse por deslizamiento o huecos de precio.
- El saldo inicial se guarda en las variables globales (F3). Bórralas al reiniciar un challenge.

