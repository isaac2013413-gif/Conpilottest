🏙️ # Simulador de Cidade Mobile

Um jogo de simulação de cidade inspirado em City Skylines para navegadores web mobile e desktop!

## 📋 Características Principais

### 🎮 Mecânicas de Jogo

- **Grid de 128x128** - Vasto mapa para construir sua cidade
- **8 Tipos de Edifícios**:
  - 🏘️ **Residenciais** - Geram população e impostos
  - 🏬 **Comerciais** - Criam empregos e renda
  - 🏭 **Industriais** - Alta produção mas poluem
  - ⚡ **Usinas de Energia** - Geram eletricidade
  - 💧 **Sistemas de Água** - Fornecem água
  - 🚔 **Polícia** - Melhoram segurança
  - 🚒 **Bombeiros** - Serviço de emergência
  - 🏥 **Hospitais** - Saúde pública

### 💰 Sistema Econômico

- Orçamento inicial: **$50,000**
- **Impostos mensais** de zonas residenciais
- **Receita comercial** gerável
- **Custos de manutenção** para cada edifício
- Recupera 50% do custo ao demolir

### 📊 Gerenciamento de Recursos

- **Eletricidade** - Produção vs. Demanda
- **Água** - Sistema de abastecimento
- **Poluição** - Afeta felicidade
- **Trânsito** - Congestionamento urbano

### 😊 Sistema de Felicidade

- Afetado por: serviços, poluição, recursos
- Influencia crescimento populacional
- Alvo: Manter acima de 60%

### 📱 Controles

#### Teclado
- **WASD / Setas** - Mover câmera
- **Espaço** - Pausar/Retomar
- **+/-** - Ajustar velocidade do jogo

#### Mouse
- **Scroll** - Zoom in/out
- **Clique esquerdo** - Construir
- **Clique direito** - Demolir

#### Mobile (Touch)
- **Dois dedos + beliscão** - Zoom
- **Arraste** - Mover câmera
- **Toque** - Construir/Demolir

## 🚀 Início Rápido

### Pré-requisitos
- Node.js 16+
- npm ou yarn

### Instalação

```bash
# Clonar repositório
git clone <url-do-repositorio>

# Entrar na pasta do projeto
cd MobileCitySimulator

# Instalar dependências
npm install

# Iniciar servidor de desenvolvimento
npm run dev
```

O jogo abrirá automaticamente em `http://localhost:5173`

### Build para Produção

```bash
npm run build
```

Os arquivos compilados estarão em `dist/`

## 📁 Estrutura do Projeto

```
MobileCitySimulator/
├── src/
│   ├── main.ts                 # Entrada principal
│   ├── managers/
│   │   ├── GameManager.ts      # Lógica central
│   │   ├── CityManager.ts      # Grid e edifícios
│   │   ├── InputManager.ts     # Entrada do usuário
│   │   ├── ResourceManager.ts  # Recursos
│   │   └── PopulationManager.ts # População
│   ├── entities/
│   │   └── Building.ts         # Classe de edifício
│   └── systems/
│       └── Renderer.ts         # Renderização Canvas
├── index.html                  # Página HTML
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## 🎯 Dicas de Jogo

1. **Comece pequeno** - Construa algumas zonas residenciais
2. **Planeje recursos** - Sempre tenha eletricidade e água
3. **Serviços importantes** - Cada 50 residências precisa de 1 polícia/bombeiro
4. **Evite poluição** - Afasta indústrias das residências
5. **Monitore orçamento** - Não gaste mais que ganha em impostos
6. **Felicidade alta = crescimento** - Invista em serviços e qualidade de vida

## 🔧 Tecnologias Utilizadas

- **TypeScript** - Linguagem tipada
- **Vite** - Build tool rápido
- **Canvas API** - Renderização gráfica
- **HTML5** - Interface web

## 📈 Roadmap Futuro

- [ ] Mais tipos de edifícios
- [ ] Sistema de desastres naturais
- [ ] Mini-map
- [ ] Temas de cidade (futurista, medieval, etc.)
- [ ] Save/Load de cidades
- [ ] Multiplayer online
- [ ] Mobile app nativo

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Faça um Fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -m 'Add nova-feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para detalhes.

## 👨‍💻 Autor

Criado com ❤️ por Isaac

## 🐛 Reportar Bugs

Encontrou um bug? Abra uma [issue](../../issues) descrevendo o problema!

---

**Aproveite construindo sua cidade! 🏙️**
