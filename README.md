# 📷 Iot_esp32cam — segurança inteligente para residências com ESP32-CAM + PIR, da detecção de movimento ao streaming web

### Arduino C/C++ · ESP32-CAM · Sensor PIR · Wi-Fi · esp_http_server · Arduino IDE / PlatformIO

![plataforma](https://img.shields.io/badge/plataforma-ESP32--CAM-4a5563) ![license](https://img.shields.io/badge/license-n%C3%A3o%20definida-4a5563)

## Status

🟢 **Concluído — projeto acadêmico aplicado / TCC de Pós-graduação em IoT.** Firmware com detecção de movimento por PIR, captura automática e manual, página de status e streaming JPEG em servidor HTTP embarcado, em duas versões (`esp32cam_v1.ino` e `esp32cam.v2.ino`). Sem testes automatizados versionados.

---

## Descrição / Contexto

Projeto de **TCC de Pós-graduação em IoT (Lato Sensu)** voltado ao desenvolvimento de um sistema IoT para monitoramento e controle de segurança residencial utilizando **ESP32-CAM** e sensor **PIR (Passive Infrared)**.

A aplicação integra detecção de movimento, captura de imagens e streaming em tempo real em um servidor web embarcado, permitindo acompanhar o estado do sensor e controlar a câmera remotamente pela rede Wi-Fi.

---

### Sobre o projeto

O sistema utiliza o **ESP32-CAM** para captura e transmissão de imagens e um sensor PIR para detecção de movimento.

Quando um movimento é identificado, o sensor aciona automaticamente a captura de uma imagem, que passa a ser disponibilizada pela interface web. O servidor HTTP embarcado também permite realizar capturas manuais, consultar o estado do sensor e visualizar o streaming contínuo da câmera.

O projeto demonstra a integração entre **IoT, sistemas embarcados, sensores, visão baseada em câmera, comunicação Wi-Fi e serviços web embarcados** em um único dispositivo.

---

## ⚙️ Funcionalidades

* **Detecção de movimento:** o sensor PIR identifica movimentações no ambiente.
* **Captura automática:** um evento de movimento dispara a captura de uma imagem.
* **Captura manual:** permite solicitar uma nova imagem diretamente pelo navegador.
* **Página de status:** apresenta o estado atual do sensor PIR e a última imagem capturada.
* **Streaming ao vivo:** disponibiliza um fluxo contínuo de imagens JPEG da câmera.
* **Servidor web embarcado:** permite controlar e consultar o dispositivo pela rede.
* **Acesso via navegador:** as funcionalidades são disponibilizadas por endpoints HTTP.

---

## 🏗️ Arquitetura

```text
                   ┌────────────────────┐
                   │      Sensor PIR    │
                   │ Detecção de evento │
                   └─────────┬──────────┘
                             │
                             ▼
┌──────────────┐      ┌──────────────────┐
│  ESP32-CAM   │─────▶│ Processamento    │
│   Câmera     │      │ e controle       │
└──────┬───────┘      └────────┬─────────┘
       │                        │
       │                        ▼
       │               ┌──────────────────┐
       └──────────────▶│ Servidor HTTP    │
                       │ Embarcado        │
                       └────────┬─────────┘
                                │
                                ▼
                       ┌──────────────────┐
                       │ Navegador / Web  │
                       │ Status / Capture │
                       │ Stream           │
                       └──────────────────┘
```

---

## 🌐 Endpoints HTTP

O servidor web embarcado disponibiliza diferentes rotas para interação com o sistema:

| Endpoint        | Função                                         |
| --------------- | ---------------------------------------------- |
| `/`             | Página principal com o estado do sensor e a última imagem |
| `/capture`      | Captura uma imagem e disponibiliza o resultado |
| `/stream`       | Transmite o fluxo contínuo de imagens JPEG     |
| `/status`       | Retorna o estado atual do sensor PIR           |
| `404 Not Found` | Resposta para rotas não reconhecidas           |

---

## 🛠️ Tecnologias

### Hardware

* ESP32-CAM
* Sensor PIR
* Sensor conectado ao pino **GPIO 13** do ESP32

### Software

* Arduino IDE ou PlatformIO
* Arduino C/C++
* Wi-Fi embarcado
* Servidor HTTP embarcado

### Bibliotecas

* `esp_camera.h`
* `WiFi.h`
* `esp_http_server.h`

---

## ⚙️ Funcionamento — Fluxo

O funcionamento do sistema segue o seguinte fluxo:

```text
Inicialização
     ↓
Conexão Wi-Fi
     ↓
Inicialização da câmera
     ↓
Inicialização do sensor PIR
     ↓
Servidor HTTP
     ↓
Monitoramento do ambiente
     ↓
Movimento detectado?
   ↙         ↘
 Não          Sim
 ↓             ↓
Continua     Captura da imagem
 monitorando      ↓
                  ↓
           Atualiza status
                  ↓
           Disponibiliza na Web
```

---

## ▶️ Como rodar localmente

### 1. Pré-requisitos

Você precisará de:

* ESP32-CAM
* Sensor PIR
* Arduino IDE ou PlatformIO
* Cabo/interface de gravação compatível com a placa
* Rede Wi-Fi disponível

---

### 2. Configurar a rede Wi-Fi

No código-fonte, configure as credenciais da rede:

```cpp
const char* ssid = "SEU_WIFI";
const char* password = "SUA_SENHA";
```

> **Importante:** não publique credenciais reais no repositório. Utilize placeholders ou variáveis de configuração.

---

### 3. Configurar a câmera

O projeto utiliza uma configuração compatível com um modelo comum de ESP32-CAM.

Caso esteja utilizando uma placa diferente, ajuste a configuração dos pinos da câmera conforme o hardware utilizado.

---

### 4. Compilar e gravar

1. Abra o projeto na Arduino IDE ou PlatformIO ([`esp32cam.v2.ino`](esp32cam.v2.ino) é a versão mais recente; [`esp32cam_v1.ino`](esp32cam_v1.ino) é a primeira versão).
2. Selecione a placa ESP32 correspondente.
3. Configure a porta serial.
4. Compile o projeto.
5. Grave o firmware no ESP32-CAM.

---

### 5. Obter o endereço IP

Após a inicialização:

1. Abra o Monitor Serial.
2. Aguarde a conexão com a rede Wi-Fi.
3. Identifique o endereço IP informado pelo ESP32.

Exemplo:

```text
192.168.x.x
```

---

### 6. Acessar a interface

Abra o endereço IP no navegador:

```text
http://192.168.x.x
```

A partir da interface web é possível:

* consultar o estado do sensor;
* visualizar a última imagem;
* solicitar uma nova captura;
* acessar o streaming da câmera.

---

## Descrição da implementação

### Conexão Wi-Fi

O ESP32 realiza a conexão com a rede configurada no firmware e disponibiliza o endereço IP utilizado para acesso ao sistema.

### Configuração da câmera

O módulo de câmera é inicializado com os parâmetros necessários para captura de imagens no ESP32-CAM.

### Detecção de movimento

O sensor PIR monitora continuamente o ambiente. Quando um movimento é detectado, o firmware atualiza o estado do sistema e aciona uma captura de imagem.

### Captura de imagem

A captura pode ocorrer de duas formas:

* automaticamente após a detecção de movimento;
* manualmente por meio do endpoint `/capture`.

### Servidor web

O sistema inicializa um servidor HTTP na porta **80**, responsável por processar as requisições recebidas e disponibilizar os recursos da aplicação.

### Streaming

O endpoint `/stream` utiliza imagens JPEG capturadas continuamente para disponibilizar um fluxo de vídeo pela rede.

### Status

O endpoint `/status` permite consultar o estado do sensor PIR e verificar se houve detecção de movimento.

---

## 📁 Estrutura do repositório

```text
Iot_esp32cam/
├── esp32cam_v1.ino    # primeira versão do firmware
├── esp32cam.v2.ino    # versão atual: PIR no GPIO 13, rotas /, /stream, /capture, /status
└── README.md
```

Cada sketch concentra a lógica de:

* configuração do hardware;
* conexão Wi-Fi;
* inicialização da câmera;
* leitura do sensor PIR;
* captura de imagens;
* servidor HTTP;
* endpoints de controle;
* streaming de imagens.

---

## O que este projeto demonstra

* Desenvolvimento de aplicações IoT com ESP32;
* Programação de sistemas embarcados em C/C++;
* Integração entre sensores e atuadores/câmeras;
* Comunicação Wi-Fi em dispositivos embarcados;
* Implementação de servidor HTTP embarcado;
* Desenvolvimento de endpoints para interação com dispositivos;
* Captura e transmissão de imagens;
* Processamento orientado a eventos;
* Integração entre hardware, firmware e interface web;
* Desenvolvimento de soluções de monitoramento remoto.

---

## ⚠️ Limitações e considerações

* A qualidade do streaming depende das condições da rede Wi-Fi.
* O desempenho da câmera está limitado pelos recursos computacionais e de memória do ESP32-CAM.
* Diferentes modelos de ESP32-CAM podem exigir ajustes na configuração dos pinos.
* O sistema depende de conectividade com a rede local para acesso à interface web.
* O protótipo não implementa, por padrão, mecanismos avançados de autenticação ou criptografia de acesso.

---

## 🗺️ Roadmap

**F0 — Protótipo do TCC** ✅ Concluída — firmware v1 e v2 com PIR, captura, status e streaming.

**F1 — Melhorias futuras** ⏳ Planejada — itens abaixo, nenhum implementado nesta versão.

### 🔮 Melhorias futuras

* Autenticação de usuários na interface web;
* Comunicação segura com HTTPS;
* Armazenamento remoto das imagens;
* Notificações automáticas após eventos de movimento;
* Integração com plataformas IoT;
* Registro histórico dos eventos detectados;
* Controle de acesso e gerenciamento de múltiplos dispositivos;
* Integração com outros sensores de automação residencial.

---

## Status

🟢 **Concluído — projeto acadêmico aplicado / TCC de Pós-graduação em IoT.**

O projeto permanece disponível para evolução e experimentação com novas funcionalidades de monitoramento, automação e segurança residencial.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

Sem licença definida no repositório; todos os direitos reservados ao autor.
