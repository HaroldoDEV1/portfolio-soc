# Projeto Integrador — GlobalWear Brasil S.A.

**Curso:** Técnico em Informática — Senac <br>
**Data:** 01/09/2026 <br>
**UC relacionada:** UC8 — Projeto Integrador (Implantação de Rede Local Cliente-Servidor) <br>
**Grupo:** 4 — São Paulo (CPS) <br>
**Tipo:** Em grupo (14 alunos)

## Proposta
Implantar e configurar uma rede corporativa cliente-servidor para a empresa fictícia **GlobalWear Brasil S.A.**, que tem unidades em São Paulo, Campinas, Santos e Presidente Prudente e um cliente na China.

O objetivo era centralizar a administração dos usuários, dos computadores e dos recursos compartilhados. A rede usa Windows Server 2025, Active Directory, DNS, GPOs e equipamentos Cisco, com segmentação por VLANs.

## O que foi construído
Uma infraestrutura de rede simulada e montada fisicamente no laboratório, com:

- 1 servidor Windows Server 2025 (em português) como controlador de domínio (`DC01`), no domínio `stefanini.corp`.
- 4 computadores clientes com Windows 10, sendo 2 notebooks, ingressados no domínio.
- 1 roteador Cisco 2900 e 1 switch Catalyst 3560.
- VLANs para São Paulo, Campinas, Santos, Presidente Prudente e China, com endereçamento /24.
- Estrutura do Active Directory com unidades organizacionais para usuários e grupos. Os grupos iniciais são Administrativo e TI.
- Pasta compartilhada no servidor, mapeada automaticamente como unidade de rede nos clientes.
- Políticas de Grupo (GPOs) para padronizar e restringir o ambiente.

> A topologia inicial previa um servidor Linux e controladores de domínio em cada unidade. Ela foi simplificada para 1 servidor Windows, 1 roteador e 1 switch, para caber no ambiente físico disponível.

### Políticas de Grupo implementadas

| GPO | Tipo | Efeito |
| :--- | :--- | :--- |
| `GPO_PapelDeParede` | Usuário | Aplica papel de parede corporativo a partir de compartilhamento de rede |
| `GPO_Bloquear_CMD` | Usuário | Impede o acesso ao Prompt de Comando |
| `GPO_Bloquear_Painel_Controle` | Usuário | Restringe o Painel de Controle e as Configurações |
| `GPO_Mapear_Unidade_G` | Usuário | Mapeia a pasta compartilhada como unidade `G:` |
| `GPO_Bloquear_Unidades_Removiveis` | Computador | Bloqueia o uso de dispositivos USB |
| `GPO_Bloqueio_5_Minutos` | Computador | Bloqueia a estação após 5 minutos de inatividade |
| `GPO_Bloquear_Instalacao_MSI` | Computador | Bloqueia a instalação de pacotes `.msi` |

### Bloqueio de sites (parcialmente concluído)
Foi criada uma política `URLBlocklist` do navegador para bloquear Instagram, X/Twitter e TikTok. Ela é uma política do navegador, **não** uma regra de firewall.

Na validação final, a política não foi propagada ao computador cliente: `edge://policy` mostrou "Nenhuma política definida". A causa provável é o vínculo da GPO com a OU dos computadores, mas isso não foi confirmado. Esse item ficou como ponto de melhoria.

## Minha contribuição
Minha contribuição no projeto foi nas áreas:
- Instalação e configuração do Windows Server 2025 e do Active Directory (domínio, OUs, usuários e grupos)
- Criação e teste das GPOs
- Compartilhamento de arquivos e mapeamento de unidade de rede
- Configuração do ambiente de clientes e ingresso no domínio
- Testes, coleta de evidências e documentação
- [PREENCHER: Cisco/VLANs, montagem física, slides, etc.]

## Tecnologias e Ferramentas Utilizadas

| Ferramenta | Finalidade no Projeto |
| :--- | :--- |
| ![Windows Server](https://img.shields.io/badge/Windows%20Server%202025-0078D4?style=for-the-badge&logo=windows&logoColor=white) | Active Directory, DNS, GPOs e compartilhamento de arquivos |
| ![Windows](https://img.shields.io/badge/Windows%2010-0078D6?style=for-the-badge&logo=windows&logoColor=white) | Estações de trabalho clientes |
| ![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white) | Roteador 2900, switch Catalyst 3560 e VLANs |
| ![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white) | Simulação inicial do ambiente |
| ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white) | Diagnóstico e `gpupdate` / `gpresult` |
| ![Perplexity](https://img.shields.io/badge/Perplexity-20808D?style=for-the-badge&logo=perplexity&logoColor=white) | Pesquisa em documentação oficial e apoio na configuração |

## Materiais
- Relatório técnico: [relatorio.pdf](relatorio.pdf)
- Slides / roteiro da apresentação: [apresentacao.pdf](apresentacao.pdf)
- Evidências (prints e relatórios `gpresult`): [evidencias/](evidencias/)
- Diagramas e topologia: [diagramas/](diagramas/)

## O que eu aprendi

* **Administração centralizada:** Como o Active Directory e as GPOs permitem aplicar regras a vários usuários e computadores sem configurar cada máquina.
* **Diferença entre política de usuário e de computador:** A GPO precisa estar vinculada à OU correta. Uma política de computador não funciona se estiver vinculada só à OU dos usuários.
* **Diagnóstico de problemas:** Uso de `gpupdate /force`, `gpresult` e `edge://policy` para descobrir por que uma política não foi aplicada.
* **Redes e segmentação:** Planejamento de endereçamento, VLANs e a função de roteador e switch.
* **Trabalho em equipe sob pressão:** Dividir tarefas entre 14 pessoas e adaptar o plano quando a configuração falhou perto da apresentação.

## Resultado
* **Status:** Deferido 
* **Observação:** Na avaliação da UC8, o Senac adota apenas o critério de competência (Deferido ou Indeferido), sem atribuição de nota numérica.
* **Retorno:** A banca destacou a boa organização da infraestrutura física e a divisão coerente das VLANs, além do funcionamento das principais GPOs e do mapeamento da unidade de rede. Como ponto de atenção, apontaram que o bloqueio de sites (URLBlocklist) não chegou a aplicar nos clientes por conta do vínculo da GPO, recomendando revisar o escopo das OUs e validar via gpresult em uma próxima entrega.
* **Pendência técnica:** Corrigir o vínculo da GPO de bloqueio de sites com a OU dos computadores e validar a aplicação com `gpresult /r /scope:computer`.
