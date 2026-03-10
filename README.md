# cloud-init-for-proxmox

## Customizar imagem
Instale dentro do proxmox o pacote `libguestfs-tools`
```bash
apt install libguestfs-tools -y
```

## Modificando a imagem de origem com pacotes adicionais

Adicionando o pacote `qemu-guest-agent`

```bash
# Backup da imagem original (Opcional)
cp ubuntu-24.04-server-cloudimg-amd64.img ubuntu-24.04-server-cloudimg-amd64-agent.img
# Modificando a imagem de destino com a adição do novo pacote
virt-customize --add ubuntu-24.04-server-cloudimg-amd64-agent.img --install qemu-guest-agent
```

## Criar template

```bash
qm create 9000 --name ubuntu-2404-cloud-template --memory 2048 --cores 2 --net0 virtio,bridge=vmbr0 --agent enabled=1 --serial0 socket --vga serial0
```

importar o disco modificado com os pacotes adicionais

```bash
qm importdisk 9000 ubuntu-24.04-server-cloudimg-amd64-agent.img local-lvm
```

Conectar o disco a vm

```bash
qm set 9000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-9000-disk-0
```

Definir boot

```bash
qm set 9000 --boot c --bootdisk scsi0
```

Adicionar cloud init drive

```bash
qm set 9000 --ide2 local-lvm:cloudinit
```

Configurações cloud init

```bash
# Adicionar usuário
qm set 9000 --ciuser admin
# Configurar senha
qm set 9000 --cipassword P455W0RD
# Configurar rede
qm set 9000 --sshkey ~/.ssh/id_rsa.pub  # Copia chave ssh do S.O do proxmox
qm set 9000 --ipconfig0 ip=192.168.1.50/24,gw=192.168.1.1 # ou para dhcp qm set 9000 --ipconfig0 ip=dhcp
qm set 9000 --nameserver "1.1.1.1 8.8.8.8"
```

# expandir disco

```bash
qm resize 9000 scsi0 20G
```

## Converter para template

```bash
qm template 9000
```

## Clonar template

```bash
qm clone 9000 101 --name vm-test
# ou clone completo
qm clone 9000 101 --name vm-test --full
```

## Redimensionar disco

Esse comando deverá ser rodado antes do primeiro boot, pois assim expandirá o disco
```bash
qm resize 101 scsi0 18G
```

## Iniciar VM
```bash
qm start 101
```

## Remover senha e permitir apenas SSH

```bash
qm set 9000 --sshkey ~/.ssh/id_rsa.pub
qm set 9000 --cipassword ""
```
