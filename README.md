# Fusos Horários — América Latina

Ferramenta web de página única para consulta de fusos horários e prefixos telefônicos dos principais países da América Latina, com referência ao horário de Brasília (São Paulo).

## Funcionalidades

- Exibição do horário atual de cada país/região em tempo real, atualizado automaticamente a cada minuto
- Indicador visual de status de horário comercial (disponível, atenção ou fora do expediente)
- Janela de melhor horário para ligar a partir de Brasília
- Prefixos telefônicos internacionais por cidade
- Alternância entre tema claro e escuro
- Layout responsivo para desktop e dispositivos móveis

## Países e fusos cobertos

| País | Fusos | Observação |
|---|---|---|
| Argentina | 1 | UTC-3 — todo o país |
| Chile | 2 | Continental (UTC-4) e Ilha de Páscoa (UTC-6) |
| Colômbia | 1 | UTC-5 — sem horário de verão |
| México | 3 | Zona Centro/Leste, Zona Pacífico e Zona Noroeste |

## Como usar

Abra o arquivo `index.html` diretamente no navegador — não é necessário servidor ou dependências externas.

```
index.html
```

## Tecnologia

- HTML5, CSS3 e JavaScript puro (sem frameworks ou bibliotecas externas)
- API nativa `Intl` / `toLocaleString` para conversão de fusos horários

## Autor

Ricardo Alves Kindermann Junior — [LinkedIn](https://www.linkedin.com/in/ricardo-alves-kindermann-junior-a1b65925)
