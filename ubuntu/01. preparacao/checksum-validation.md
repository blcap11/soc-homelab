
# 01 - Preparação do ambiente

## 1. Download da imagem Ubuntu

Foi realizado o download da imagem ISO do Ubuntu diretamente do site oficial da Canonical.

- **Sistema operacional:** Ubuntu Desktop
- **Origem:** [Site oficial do Ubuntu](https://ubuntu.com/download/desktop)
- **Arquivo:** ubuntu-26.04.1-desktop-amd64.iso
- **Objetivo:** Utilizar o Ubuntu como sistema operacional para o laboratório SOC.

## 2. Verificação de integridade (SHA-256)

Após o download, foi realizada a verificação da integridade do arquivo utilizando o comando `Get-FileHash`, disponível no PowerShell do Windows.

### Comando utilizado

```powershell
Get-FileHash C:\Users\bruno.cintra\Downloads\ubuntu-26.04.1-desktop-amd64.iso
```

### Procedimento

1. Calculado o hash SHA-256 da imagem ISO baixada.
2. Consultado o checksum SHA-256 disponibilizado pela Canonical.
3. Comparados os valores obtidos.

### Resultado da validação

- **Hash local:** [601E30FBF5D97759367C632E2C33630665039B7E2158FD068403DA3CCF1BDA1F]
- **Hash oficial:** [601e30fbf5d97759367c632e2c33630665039b7e2158fd068403da3ccf1bda1f] 
- **Resultado:** [Integridade validada]

**Conclusão:** [A comparação entre os valores obtidos apresentou correspondência entre o hash calculado localmente e o hash oficial disponibilizado pelo fabricante.]

## 3. Evidências

As evidências do procedimento estão armazenadas na pasta `evidencias/`.

- `ubuntu-download.png`: Registro do download da imagem ISO.
- `ubuntu-file.png`: Registro do download da imagem ISO.
- `ubuntu-hash.png`: Registro da execução do Get-FileHash e comparação com o checksum oficial.

---
**Projeto:** SOC Home Lab  
**Etapa:** 01 - Preparação do ambiente
