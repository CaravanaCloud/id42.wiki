```mermaid
flowchart LR
    subgraph Core
      Kernel
    end
    App(App Flutter) --> Api(API Quarkus) --> Core --> DB[(Database)]
    Bot(Bot Telegram) --> Lex[[Amazon Lex]] & Core
    Telegram[[Telegram]] --> Bot
```