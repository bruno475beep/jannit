# JANN'IT

Modelador de plantas arquitetônicas que roda no navegador, num espírito de BIM simplificado.

**Abrir:** https://bruno475beep.github.io/jannit/

- Paredes com snap, cotas e comprimento digitado (número + Enter)
- Portas e janelas, com dobradiça e lado invertíveis
- Ambientes com área útil e perímetro calculados pela face interna das paredes
- Planta de fundo (PNG/JPG) com calibração de escala
- Vista 3D ao lado, com corte de altura
- Desfazer/refazer, salvamento automático no navegador e exportação/importação em JSON

É um único `index.html`, sem build. O 3D usa three.js (r128, via CDN).

Atalhos: `V` selecionar · `W` parede · `P` porta · `J` janela · `F`/`G` inverter porta · `E` enquadrar · `Ctrl+Z` desfazer · `Espaço` + arrastar move a vista.
