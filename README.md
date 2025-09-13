🛠️ COMANDOS ESSENCIAIS PARA TÉCNICOS EM HARDWARE (CMD / DOS)

🔍 Diagnóstico de Hardware
| Comando                              | Função                                                                             |
| ------------------------------------ | ---------------------------------------------------------------------------------- |
| `systeminfo`                         | Exibe informações completas do sistema (processador, memória, BIOS, etc.)          |
| `wmic cpu get name`                  | Exibe o modelo do processador                                                      |
| `wmic memorychip get capacity,speed` | Mostra a capacidade e velocidade dos pentes de RAM                                 |
| `wmic diskdrive get status`          | Verifica a integridade dos discos (SMART)                                          |
| `chkdsk C:`                          | Verifica e corrige erros no disco C:                                               |
| `chkdsk C: /f /r`                    | Corrige setores defeituosos e tenta recuperar dados                                |
| `sfc /scannow`                       | Verifica e repara arquivos corrompidos do sistema                                  |
| `driverquery`                        | Lista todos os drivers instalados                                                  |
| `msinfo32`                           | Abre a interface gráfica com informações detalhadas do sistema (útil para suporte) |

🌐 Rede e Conectividade (Importante para hardware de rede)

| Comando              | Função                                                   |
| -------------------- | -------------------------------------------------------- |
| `ipconfig /all`      | Exibe todas as configurações de IP e adaptadores de rede |
| `ping [endereço]`    | Testa a conexão com outro host (ex: `ping 8.8.8.8`)      |
| `tracert [endereço]` | Mostra a rota que o pacote percorre até o destino        |
| `netstat -ano`       | Exibe conexões de rede ativas e seus processos           |
| `nslookup [domínio]` | Verifica resolução DNS                                   |
| `arp -a`             | Mostra a tabela ARP (endereços MAC e IP conhecidos)      |
| `getmac`             | Mostra o endereço MAC da máquina                         |

💾 Discos, Partições e Boot

| Comando               | Função                                                           |
| --------------------- | ---------------------------------------------------------------- |
| `diskpart`            | Abre utilitário para gerenciar partições de disco (cuidado!)     |
| `list disk`           | Dentro do `diskpart`, lista os discos conectados                 |
| `list volume`         | Lista os volumes montados (com letras)                           |
| `select disk X`       | Seleciona o disco X para formatação, limpeza, etc.               |
| `clean`               | Limpa a tabela de partições (útil para zerar pendrives com erro) |
| `bootrec /fixmbr`     | Repara o MBR (usado em reparos de boot)                          |
| `bootrec /fixboot`    | Repara o setor de boot                                           |
| `bootrec /scanos`     | Verifica sistemas operacionais instalados                        |
| `bootrec /rebuildbcd` | Reconstrói o gerenciador de boot                                 |

📄 Outros úteis no dia a dia técnico

| Comando                    | Função                                                              |
| -------------------------- | ------------------------------------------------------------------- |
| `devmgmt.msc`              | Abre o Gerenciador de Dispositivos                                  |
| `compmgmt.msc`             | Abre o Gerenciamento do Computador (com disco, usuários, eventos)   |
| `eventvwr`                 | Abre o Visualizador de Eventos (log de falhas de hardware/software) |
| `powercfg /batteryreport`  | Gera um relatório da bateria (em notebooks)                         |
| `dxdiag`                   | Diagnóstico de DirectX – útil para checar placa de vídeo e som      |
| `shutdown /r /t 0`         | Reinicia o computador imediatamente                                 |
| `tasklist`                 | Lista os processos em execução                                      |
| `taskkill /IM nome.exe /F` | Finaliza um processo específico à força                             |

🧪 Comandos com WMIC (acesso à WMI – informações profundas)
| Comando                                                           | Função                                |
| ----------------------------------------------------------------- | ------------------------------------- |
| `wmic bios get serialnumber`                                      | Mostra o número de série da placa-mãe |
| `wmic baseboard get product,manufacturer`                         | Mostra modelo da placa-mãe            |
| `wmic path Win32_VideoController get name`                        | Mostra a placa de vídeo instalada     |
| `wmic logicaldisk get name,description,filesystem,size,freespace` | Exibe info dos discos e espaço livre  |

