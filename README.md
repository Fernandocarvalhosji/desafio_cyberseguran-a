# desafio_cyberseguranca

## Ambiente de laboratório e escopo

- **Hipervisor:** Oracle VirtualBox
- **Máquina atacante:** Kali Linux — `192.168.56.102`  
  Utilizada para executar varreduras, enumeração e testes de exploração.
- **Máquina-alvo:** Metasploitable 2 — `192.168.56.101`  
  Ambiente propositalmente vulnerável, autorizado para fins educacionais e de validação técnica.

## 1. Validação de conectividade (ICMP Echo)

- **Etapa:** Reconhecimento ativo e verificação de alcance da rede
- **Origem:** Kali Linux (VirtualBox)
- **Alvo:** Metasploitable 2 (`192.168.56.101`)
- **Comando executado:**

  ```bash
  ping -c 3 192.168.56.101

- Descrição técnica: Foram enviados três pacotes ICMP Echo Request para verificar se o host-alvo está ativo e acessível na sub-rede privada do laboratório (192.168.56.0/24).
- Impacto potencial: Não há impacto direto de exploração. O teste confirma a comunicação na camada de rede e verifica se o tráfego ICMP não está bloqueado.
