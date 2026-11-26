# golondrinas

La web del cliente **Posada El Rincón de las Golondrinas** (Sanare, Lara), en su dominio propio https://fincaagroturisticarincondelasgolondrinas.com. Acuerdos y pagos: solo en `agencia-carlos\contexto\clientes.md` (este repo es público).

**No se edita a mano.** Todo sale del generador `contexto-claude-code\_generadores\golondrinas.py` (con `golondrinas_estilos.css` y `golondrinas_sitio.js`). Desde `_generadores`:

```
python golondrinas.py "..\..\golondrinas" --dominio
python golondrinas.py "..\..\Paginas_webs\golondrinas"
```

La primera línea es este repo (con CNAME). La segunda es la copia de siempre en `thecarlos583.github.io/Paginas_webs/golondrinas/`, que apunta aquí con canonical. Los textos del Sr. Pedro van tal cual (solo tildes, mayúsculas y espacios).

Estado, pendientes y decisiones: `ESTADO.md` (actualízalo al terminar cada tarea).
