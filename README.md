# JANN'IT

Modelador de plantas arquitetônicas que roda no navegador, num espírito de BIM simplificado.

**Abrir:** https://bruno475beep.github.io/jannit/

- Paredes com snap, cotas e comprimento digitado (número + Enter)
- Portas e janelas, com dobradiça e lado invertíveis
- Móveis: armários, bancadas com cuba, torneiras, cooktop, geladeira, louças, camas, sofás, mesas e mais. Perto de uma parede, o móvel encosta nela e se alinha aos vizinhos. Caixas e estantes empilham
- "Nossos móveis": peças da nossa casa modeladas a partir de fotos (fogão Invita, mesa rústica, sofá, cama capitonê, Puff da Lichia…)
- Ambientes com área útil e perímetro calculados pela face interna das paredes
- Planta de fundo (PNG/JPG) com calibração de escala
- Vista 3D ao lado, com corte de altura e paredes recortadas automaticamente (as do lado da câmera abaixam enquanto você gira)
- Projetos: vários projetos salvos no navegador, cópias automáticas antes de Novo/Abrir/Exemplo, e arquivo `.jannit.json` para guardar ou mandar para alguém
- Pisos por ambiente (madeira, terracota na cozinha e na área de serviço, porcelanato no banheiro)
- Desfazer/refazer e salvamento automático no navegador

É um único `index.html`, sem build. O 3D usa three.js (r128, via CDN).

Atalhos: `V` selecionar · `W` parede · `P` porta · `J` janela · `M` móveis · `R` girar · `D` duplicar · `F`/`G` inverter porta · `E` enquadrar · `Ctrl+Z` desfazer · `Espaço` + arrastar move a vista.
