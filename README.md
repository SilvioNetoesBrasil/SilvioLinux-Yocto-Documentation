# SilvioLinux - Distro Linux Minimalista

SilvioLinux é uma distribuição Linux **ultra leve e minimalista** baseada no Yocto Project, projetada para rodar em computadores antigos e com recursos limitados. Possui **gerenciador de pacotes `opkg`** e pode ser instalada usando o **Refracta Installer**.

---

## Autor

**Copyright © Sílvio Ramalho Neto da Silva**

---

## Requisitos de Sistema

### Mínimos
- CPU: Pentium 233 MHz
- RAM: 128 MB
- Disco: 1.4 GB
- Display: VGA básico
- Boot: BIOS padrão

### Recomendados
- CPU: Pentium 266 MHz
- RAM: 160 MB
- Disco: 1.8 GB
- Display: VGA ou superior
- Boot: BIOS padrão

---

## Instalação

O SilvioLinux é instalado usando o **Refracta Installer**, um instalador gráfico leve.

```bash
sudo silviolinux-refracta-installer

## Atualização

O SilvioLinux é atualizado usando o **Refracta Installer**, um instalador gráfico leve.

```bash
opkg update    # Atualiza a lista de pacotes disponíveis
opkg upgrade   # Atualiza os pacotes instalados para a versão mais recente

## Instalação de Pacote

Instalar Pacote no SilvioLinux usando o **Refracta Installer**, um instalador gráfico leve.

```bash
# Instalar um pacote
opkg install firefox-esr

# Remover um pacote
opkg remove firefox-esr

# Atualizar um pacote
opkg upgrade firefox-esr

# Procurar por pacotes
opkg search firefox-esr

