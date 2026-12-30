# Servidor caseiro

Um **notebook antigo** que rodava Windows 7 virou um servidor Linux em casa. Uso para hospedar meus projetos e praticar administração de sistemas.

## Hardware

| Item | Especificação |
|---|---|
| Máquina | Notebook Lenovo antigo |
| Processador | Intel Core i3 M 380 (2 núcleos, 4 threads) |
| Memória | 2 GB de RAM |
| Rede | Cabeada, com IP fixo |

## Software

- **Debian 13**, sem interface gráfica
- **SSH** para administração remota
- **Cockpit** como painel web
- **MariaDB** como banco de dados
- **systemd** para rodar as aplicações como serviço
- **Tailscale Funnel** para publicar na internet

## Como uma aplicação fica no ar

```mermaid
flowchart LR
    A[Navegador] -- HTTPS --> B[Tailscale Funnel]
    B --> C[Aplicação :8080]
    C --> D[(MariaDB)]
    subgraph Servidor - Debian 13
    C
    D
    end
```

## Decisões

- **Sem interface gráfica:** sobra mais memória para as aplicações, o que importa com 2 GB
- **Usuário próprio para a aplicação:** ela não roda como root
- **Segredos fora do código:** senhas e chaves ficam em um arquivo de ambiente no servidor
- **Heap do Java limitado a 384 MB:** para caber no hardware
- **Tailscale Funnel:** dá HTTPS sem abrir portas no roteador

## Hospedado aqui

- [crud-api](https://github.com/Kaique-Emanuel/crud-api): sistema de estoque e vendas em Spring Boot. [Ver demo](https://servidor.tailbd504e.ts.net) (pode ficar temporariamente fora do ar)
