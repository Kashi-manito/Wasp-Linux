# WASP LINUX
## Documento Técnico Mestre
**Versão:** 1.0  
**Data:** Dezembro de 2026  
**Status:** Planejamento  
**Arquitetura:** x86-64

---

# 1. Visão geral

O Wasp Linux será uma distribuição Linux personalizada, desenvolvida com foco em:

- Desempenho.
- Leveza.
- Jogos.
- Compatibilidade com computadores antigos.
- Personalização.
- Segurança.
- Facilidade de utilização.

O objetivo mínimo de hardware é 4 GB de RAM, com suporte à arquitetura x86-64.

O projeto terá duas edições:

### Wasp Performance
- Foco em computadores modestos.
- Menor consumo de RAM.
- Menos serviços em segundo plano.
- Interface otimizada.
- Melhor aproveitamento do hardware disponível.

### Wasp Gaming
- Foco em jogos.
- Drivers adequados para GPUs.
- Ferramentas de jogos.
- Otimizações de desempenho.
- Compatibilidade com tecnologias gráficas.

As duas edições compartilharão a mesma base, evitando duplicação desnecessária.

# 2. Base do sistema

- Estratégia de construção inspirada no Linux From Scratch (LFS).
- Gerenciador de pacotes: Pacman.
- Inicialização: systemd.
- Bootloader: systemd-boot.
- Sistemas de arquivos: EXT4 e Btrfs.
- Arquitetura: x86-64.
- Compilação de componentes a partir do código-fonte.
- Kernel Linux oficial com patches e configurações mantidos pelo Wasp.

O projeto utilizará componentes estáveis e atualizações cuidadosamente testadas.

# 3. Kernel e desempenho

O Wasp Core terá:

- Configurações específicas para Performance e Gaming.
- Scheduler original do Linux, com ajustes testados.
- Gerenciamento inteligente de RAM.
- Seleção adequada entre ZRAM e Zswap.
- Gerenciamento adaptativo de CPU.
- Detecção e configuração de GPUs NVIDIA, AMD e Intel.
- Otimizações de armazenamento SSD, HDD e NVMe.
- Inicialização inteligente de serviços.
- Monitoramento térmico.
- Otimizações de rede.

As proteções térmicas do hardware e firmware nunca deverão ser desativadas.

# 4. Gerenciamento de energia

Sistema híbrido utilizando mecanismos nativos do Linux e ferramentas próprias.

Aplicativo: Wasp Battery.

Recursos:
- Perfis Performance, Balanced e Power Saving.
- Monitoramento de bateria.
- Monitoramento de desgaste, quando disponível.
- Estimativa de autonomia.
- Otimização de notebooks.
- Integração com KDE Power Management.

# 5. Wasp Desktop

Ambiente baseado no KDE Plasma.

Componentes:
- Wayland como sessão padrão.
- XWayland para compatibilidade com aplicativos antigos.
- SDDM como gerenciador de login.
- PipeWire para áudio.
- NetworkManager para rede.

### Identidade visual

Cores oficiais:
- Amarelo.
- Dourado.
- Preto.
- Branco.

Logo: vespa estilizada em amarelo e preto, com asas brancas e um W integrado.

### Personalização

- Temas Dark e Light.
- Painel inferior tradicional.
- Dock opcional.
- Transparências.
- Widgets.
- Efeitos visuais.
- Editor de temas próprio.
- Modos Minimalista, Moderno e Cinematográfico.

Componentes visuais próprios:
- Wasp Boot.
- Wasp Login.
- Wasp Lock.
- Wasp Notifications.
- Wasp Control Center.

# 6. Aplicativos oficiais

| Aplicativo | Tecnologia ou base |
|---|---|
| Wasp Files | Dolphin |
| Wasp Terminal | Konsole |
| Wasp Monitor | Aplicativo próprio |
| Wasp Download | Aplicativo próprio |
| Wasp Store | Base KDE Discover |
| Wasp App Manager | Aplicativo próprio |
| Wasp Recovery | Aplicativo próprio |
| Wasp Print | CUPS + SANE |
| Wasp Bluetooth | BlueZ + BlueDevil |
| Wasp Camera | V4L2 + PipeWire |
| Wasp Audio | PipeWire |
| Wasp Network | NetworkManager |
| Wasp Devices | Subsistemas Linux |
| Wasp Cooling | Monitoramento nativo Linux |

### Aplicativos adicionais

- Firefox com configuração Wasp Secure.
- uBlock Origin.
- Haruna.
- LibreOffice.
- Spectacle.
- Kooha.
- OBS Studio.
- Micro.
- Spotify opcional via Flatpak.

O Wasp Terminal utilizará Fish como shell padrão.

# 7. Gerenciamento de pacotes

O Wasp utilizará:

- Pacman.
- Flatpak.
- AppImage.

A loja oficial será chamada Wasp Store.

O Wasp App Manager oferecerá:
- Instalação e remoção.
- Atualizações.
- Gerenciamento de permissões.
- Histórico.
- Dependências.
- Suporte aos três formatos de aplicativos.

# 8. Repositórios

A arquitetura combinará organização por finalidade e canais de lançamento.

### Repositórios por finalidade

- Wasp Core: componentes fundamentais.
- Wasp Apps: aplicativos.
- Wasp Drivers: drivers e firmware.

### Canais

- Stable.
- Testing.

As edições Performance e Gaming utilizarão perfis próprios de pacotes.

### Segurança dos pacotes

Todos os pacotes dos repositórios oficiais deverão possuir assinaturas criptográficas.

O sistema deverá:
- Verificar assinaturas.
- Verificar integridade.
- Proteger chaves confiáveis.
- Rejeitar pacotes com assinaturas inválidas.

Essa proteção será obrigatória e não poderá ser silenciosamente desativada por perfis personalizados.

# 9. Atualizações

O Wasp terá um gerenciador próprio de atualizações integrado ao Pacman.

Recursos:
- Verificação automática.
- Notificações.
- Instalação controlada pelo usuário.
- Histórico de atualizações.
- Respeito aos canais Stable e Testing.
- Nenhuma reinicialização inesperada.

# 10. Segurança e recuperação

### Firewall

Utilizar nftables como solução principal, com suporte IPv4 e IPv6.

### Wasp Recovery

Ferramenta gráfica de recuperação com:
- Snapshots Btrfs.
- Restauração do sistema.
- Reparo de inicialização.
- Recuperação de pacotes.
- Estratégia alternativa de backup e restauração para EXT4.

# 11. Compatibilidade com Windows

O Wasp buscará a maior compatibilidade prática possível com aplicativos e jogos Windows.

A camada de compatibilidade deverá utilizar:

- Wine.
- Proton.
- DXVK.
- VKD3D-Proton.

Recursos planejados:
- Detecção de aplicativos.
- Seleção de versões adequadas.
- Instalação de dependências.
- Prefixos isolados.
- Configurações por aplicativo.
- Otimizações conforme o hardware.
- Indicadores de compatibilidade.

Alguns jogos e aplicativos continuarão incompatíveis, especialmente quando dependerem de determinados sistemas anticheat, DRM ou drivers exclusivos do Windows.

Máquinas virtuais poderão ser utilizadas como alternativa para alguns programas.

# 12. Wasp Build System (WBS)

Sistema próprio de compilação e gerenciamento de construção do Wasp.

### Tecnologia

- Linguagem: Rust.
- Licença: GPL-3.0.
- Interface: CLI + GUI.
- API: REST + gRPC.
- Banco local: SQLite.
- PostgreSQL opcional para infraestrutura compartilhada.

### Arquitetura

Núcleo modular com módulos de:
- Compilação.
- Dependências.
- Cache.
- Segurança.
- Gerenciamento de pacotes.
- API.

### Recursos

- Compilação paralela inteligente.
- Controle de uso de CPU e RAM.
- Cache avançado.
- Builds reproduzíveis.
- Relatórios de erros.
- Logs Basic, Detailed e Debug.
- Testes automatizados.
- Integração com Pacman.

### Plugins

- Plugins oficiais integrados.
- Plugins externos.
- Plugins nativos em Rust.
- Plugins WASM isolados.
- SDK oficial.
- Controle de permissões e sandbox.

### Interface gráfica

Modo simples por padrão e modo avançado com:
- Gráficos.
- Processos de compilação.
- Dependências.
- Estatísticas.
- Monitoramento.

Documentação interativa integrada.

# 13. VPN Wasp

Proposta de serviço próprio baseado em WireGuard.

Regiões inicialmente planejadas:
- Brasil.
- Estados Unidos.
- Europa.

Plano gratuito proposto:
- 50 GB mensais.
- Renovação manual.
- Notificações de consumo.

Pacotes pagos propostos:
- 25 GB: US$ 1,99.
- 50 GB: US$ 5,50.
- 100 GB: US$ 10,99.

Validade dos pacotes pagos: 30 dias.

Recursos:
- Kill Switch configurável.
- Seleção manual de servidores.
- Seleção automática de servidor adequado.
- Aplicativo próprio.
- Integração com KDE.

**Observação:** esse serviço dependerá de infraestrutura, servidores, financiamento, auditorias de segurança, política de privacidade, sistema de pagamentos e suporte. Ainda não existe serviço operacional.

# 14. Personalização e identidade

O Wasp deverá oferecer personalização ampla sem comprometer o desempenho.

A identidade visual utilizará:
- Amarelo.
- Dourado.
- Preto.
- Branco.
- Logo oficial da vespa.

# 15. Estratégia de desenvolvimento

O desenvolvimento está planejado para começar no Natal de 2026.

### Fases propostas

1. Preparação do ambiente.
2. Estruturação dos repositórios.
3. Construção da base Wasp Core.
4. Integração do Pacman.
5. Kernel e configurações.
6. Construção do Wasp Desktop.
7. Desenvolvimento do WBS.
8. Aplicativos próprios.
9. Segurança e recuperação.
10. Integração de jogos e compatibilidade.
11. Testes de hardware.
12. Geração das ISOs.

# 16. Regras do projeto

- Não sacrificar segurança em nome de desempenho.
- Não prometer compatibilidade universal.
- Não desativar proteções térmicas.
- Testar atualizações antes de publicá-las.
- Evitar serviços desnecessários.
- Manter documentação.
- Priorizar estabilidade.
- Não confundir funcionalidades planejadas com implementadas.

# 17. Estado atual

**Situação: PLANEJAMENTO.**

Nenhuma das funcionalidades descritas neste documento deve ser considerada implementada apenas por estar especificada.

O documento será atualizado conforme decisões técnicas, desenvolvimento e testes forem realizados.

---

**WASP LINUX — Lightweight. Powerful. Yours.**
