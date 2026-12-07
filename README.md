<div align="center">

# 💿 WinParaUSB

*Instala o Windows a partir da ISO oficial em um HD/SSD externo (Windows portátil) ou em outro disco interno.*

<img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell"/>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white" alt="plataforma"/>
<img src="https://img.shields.io/badge/vers%C3%A3o-1.1-2ea44f?style=flat-square" alt="versão"/>
<img src="https://img.shields.io/badge/status-Em%20testes-f59e0b?style=flat-square" alt="status"/>
<img src="https://img.shields.io/badge/c%C3%B3digo-fechado-6b7280?style=flat-square" alt="código"/>
<img src="https://img.shields.io/badge/feito%20com-IA%20%C2%B7%20Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="feito com"/>

</div>

<p align="center"><img src="docs/capa.png" alt="WinParaUSB" width="820"/></p>

## 💡 Por que este projeto existe

Eu queria ter um Windows completo num SSD externo, que liga em qualquer PC, sem depender de programas pagos ou de linha de comando. O WinParaUSB junta todos os passos num assistente simples.

## 🎯 Objetivo

Transformar a ISO oficial do Windows em um sistema instalado e inicializável num disco externo ou interno, em 5 passos guiados.

## ✨ O que ele faz

- Assistente em 5 passos: Destino → Windows → Disco → Confirmar → Instalação
- Lê as edições da ISO (`install.wim`, `.esd` ou `.swm`) com detalhes de cada uma
- Particiona em GPT/UEFI ou MBR (BIOS + UEFI)
- Ajustes para Windows portátil: PortableOperatingSystem, SanPolicy, sem hibernação e BypassNRO (opcional)
- Checagem de espaço antes de começar
- Gera um `.exe` próprio com PS2EXE

## 🛠️ Feito com

<img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell"/> <img src="https://img.shields.io/badge/WPF-0078D4?style=flat-square&logo=windows&logoColor=white" alt="WPF"/> <img src="https://img.shields.io/badge/DISM-444?style=flat-square" alt="DISM"/> <img src="https://img.shields.io/badge/diskpart-444?style=flat-square" alt="diskpart"/> <img src="https://img.shields.io/badge/bcdboot-444?style=flat-square" alt="bcdboot"/>

## 🚀 Como usar

1. Baixe a ISO oficial do Windows no site da Microsoft
2. Dê dois cliques em `Iniciar_WinParaUSB.bat` (abre como administrador)
3. Escolha o destino, a ISO, a edição e o disco
4. Confira o resumo - *o disco escolhido será apagado* - e confirme

## ⌨️ Comandos

| Comando | O que faz |
|---|---|
| `Iniciar_WinParaUSB.bat` | Abre o assistente como administrador |

## 📋 Requisitos

- Windows 10 ou 11
- PowerShell 5.1
- Permissão de administrador
- ISO oficial do Windows
- Disco de destino (será apagado)

## 🔒 Segurança e limites

- *O disco de destino é apagado por completo* - confira duas vezes antes de confirmar
- Use apenas ISOs oficiais da Microsoft

## 🤖 Como foi feito

Este projeto foi criado com *Vibe Coding*: eu defini o problema, descrevi o comportamento esperado, testei e revisei cada versão, e o código foi escrito em parceria com o *Claude*, a IA da Anthropic. As decisões, os testes e a responsabilidade pelo projeto são minhas.

Achou um problema ou tem uma ideia? Abra uma [issue](https://github.com/HenriqueAlvesAlmeida/winparausb/issues). 🙌

## 🗺️ Histórico e próximos passos

- [x] v1.0: interface simples, só USB
- [x] v1.1: assistente WPF e modo HD/SSD interno
- [ ] Testar boot em outro PC
- [ ] Clonar o Windows atual (VSS + DISM) para o disco USB

## 📄 Licença

Projeto de código fechado: este repositório mostra o que o programa faz e como usar. Veja [LICENSE](LICENSE).

---
<p align="center"><sub>Feito por <a href="https://github.com/HenriqueAlvesAlmeida">@HenriqueAlvesAlmeida</a> com Vibe Coding + Claude</sub></p>
