# Sunvolt - Site Survey Application

Sistema profissional de levantamento para instalações solares, otimizado para iPad (uso externo e interno).

**Versão atual**: V7 (consolidada)  
**Status**: Repositório oficial e único do projeto.

## Funcionalidades principais

- Formulário multi-etapas (6 seções)
- Nome do técnico (persistente)
- Checagens de sistema (WiFi, aterramento, gás, quadro, medidor, tanque)
- Avaliação de múltiplos telhados com cálculo de painéis
- Upload e compressão de fotos (até 20)
- Desenho em canvas para sketches
- Preferências do cliente (inversor, bateria, EPS, Eddi, bird protector, WiFi booster, link Google Photos)
- Notas com entrada de voz
- Geração de PDF profissional
- Exportação em JSON
- Histórico local (localStorage)
- Salvar/Carregar progresso em JSON
- Integração opcional com Google Drive
- Modo claro / escuro / alto contraste
- Otimizado para iPad (alto contraste, touch targets grandes)

## Melhorias da V7

- Compressão de imagem mais agressiva (`MAX_IMAGE_SIZE = 1000`, qualidade 0.75) para evitar problemas de memória
- Funções `debounce` e `throttle` para melhor performance
- Lazy loading da seção de telhados
- Campo de técnico, WiFi booster e link do Google Photos

## Como usar

1. Abra o `index.html` no navegador (Safari no iPad recomendado)
2. Preencha as 6 seções
3. Na última seção, gere o PDF ou exporte o JSON

### Salvar e continuar depois
- Clique no ícone de disquete para baixar o progresso em JSON
- Clique no ícone de pasta para carregar um JSON salvo

## Estrutura

```
/
├── index.html
├── styles.css
├── app.js
└── README.md
```

## Configuração Google Drive (opcional)

No arquivo `app.js`, substitua:
```js
const GOOGLE_CLIENT_ID = 'SEU_CLIENT_ID';
const GOOGLE_API_KEY = 'SUA_API_KEY';
```

## Licença

© Sunvolt - Todos os direitos reservados
