#  Detector de Risco de Chuva — Global Solution 2026

> **Disciplina:** Edge Computing & Computer Systems  
> **Professores:** Prof. Paulo Marcotti · Prof. Lucas Demetrius  
> **Curso:** Engenharia de Software — 1º Ano · FIAP  
> **Tema:** Indústria Espacial — O Código que Move o Universo  
> **Simulador:** [Wokwi](https://wokwi.com)

---

##  Descrição do Projeto

Este projeto simula uma **estação meteorológica de solo** que detecta e classifica o **risco de chuva e tempestade** em 4 níveis em tempo real. A solução se integra ao tema da Indústria Espacial ao representar o papel das estações terrestres no ecossistema de monitoramento climático — complementando os dados coletados por satélites de sensoriamento remoto (como os da ESA/Copernicus e do INPE).

Enquanto satélites fornecem visão macro de eventos climáticos, estações de solo como esta proveem dados hiperlocais e em tempo real, fundamentais para sistemas de alerta precoce de enchentes, tempestades e desastres naturais.

---

##  Objetivo da Solução

- Detectar a presença e intensidade de chuva via sensor analógico
- Classificar o nível de risco em **4 estágios**: Sem Chuva, Risco Baixo, Risco Médio e Risco Alto (Tempestade)
- Emitir alertas visuais (LEDs) e sonoros (buzzer) proporcionais ao nível de risco detectado
- Exibir o status em tempo real num display LCD 16x2
- Demonstrar como dispositivos de edge computing atuam como nós terrestres dentro de uma rede maior de monitoramento espacial/satelital

**ODS relacionados:** ODS 13 (Ação Climática) · ODS 11 (Cidades Inteligentes) · ODS 9 (Inovação e Infraestrutura)

---

##  Componentes Utilizados

| Componente | Quantidade | Função |
|---|---|---|
| Arduino Uno | 1 | Microcontrolador principal |
| Sensor de Chuva (módulo analógico) | 1 | Leitura da intensidade de chuva |
| Display LCD 16x2 | 1 | Exibição do nível de risco e status |
| LED Verde | 1 | Sem chuva |
| LED Amarelo | 1 | Risco baixo |
| LED Vermelho + LED Verde (laranja) | 2 | Risco médio |
| LED Vermelho | 1 | Risco alto / Tempestade |
| Buzzer passivo | 1 | Alerta sonoro progressivo |
| Resistor 220Ω | 5 | Proteção dos LEDs |
| Potenciômetro 10kΩ | 1 | Simulação do sensor no Wokwi |
| Protoboard + Jumpers | — | Conexões do circuito |

> **Nota sobre a simulação:** No Wokwi, o sensor de chuva é simulado por um potenciômetro ligado à entrada analógica A0. Girando o potenciômetro, você varia o valor lido (0–1023) e simula diferentes níveis de molhamento do sensor.

---

##  Explicação do Funcionamento

O sistema opera em loop contínuo realizando as seguintes etapas:

### 1. Leitura do Sensor
O Arduino lê o valor analógico do sensor (pino A0). O módulo de chuva real produz tensão inversamente proporcional à umidade: **0 = muito molhado / tempestade**, **1023 = completamente seco**.

### 2. Classificação por Threshold — 4 Níveis de Risco

```
Valor analógico ≥ 800  →  SEM CHUVA   verde
Valor analógico ≥ 550  →  RISCO BAIXO  amarelo
Valor analógico ≥ 300  →  RISCO MÉDIO  laranja
Valor analógico < 300  →  RISCO ALTO   vermelho (Tempestade)
```

### 3. Atualização das Saídas
Sempre que o estado muda, o sistema atualiza:

| Nível | LED | LCD | Buzzer |
|---|---|---|---|
| Sem Chuva |  Verde | "SEM CHUVA / RISCO: NENHUM" | Silencioso |
| Risco Baixo |  Amarelo | "CHUVA LEVE / RISCO: BAIXO" | Bip a cada 2,5s (600Hz) |
| Risco Médio |  Laranja | "CHUVA FORTE / RISCO: MEDIO" | Bip a cada 900ms (900Hz) |
| Risco Alto |  Vermelho | "TEMPESTADE! / RISCO: ALTO!" | Bip urgente a cada 250ms (1400Hz) |

> O efeito laranja é obtido acendendo simultaneamente um LED vermelho (pino 10) e um LED verde (pino 6).

### 4. Serial Monitor
Todos os eventos de mudança de estado são logados via `Serial.println()` a 9600 baud para depuração.

---

##  Estrutura do Circuito

```
Arduino Uno
│
├── A0  ──────────────── Sensor de Chuva (sinal analógico)
│
├── D2  ──────────────── LCD D4
├── D3  ──────────────── LCD D5
├── D4  ──────────────── LCD D6
├── D5  ──────────────── LCD D7
├── D12 ──────────────── LCD RS
├── D13 ──────────────── LCD EN
│
├── D8  ── R220Ω ─────── LED Verde    (sem chuva)
├── D9  ── R220Ω ─────── LED Amarelo  (risco baixo)
├── D10 ── R220Ω ─────── LED Vermelho (risco médio — componente laranja)
├── D6  ── R220Ω ─────── LED Verde    (risco médio — componente laranja)
├── D7  ── R220Ω ─────── LED Vermelho (risco alto / tempestade)
│
├── D11 ──────────────── Buzzer (+)
│
├── 5V  ──────────────── VCC (LCD, Sensor)
└── GND ──────────────── GND (todos os componentes)
```

---

##  Instruções de Execução

### No Simulador Wokwi

1. Acesse o link da simulação: **( https://wokwi.com/projects/466057722132446209 ) **
2. Clique em **"Start Simulation"** 
3. Gire o potenciômetro para simular diferentes níveis de risco:
   - Posição máxima (sentido horário) → sem chuva (verde)
   - ¾ do curso → risco baixo (amarelo)
   - Metade do curso → risco médio (laranaja)
   - Posição mínima (anti-horário) → risco alto / tempestade (vermelho)
4. Observe os LEDs, o LCD e ouça o buzzer reagindo em tempo real

### Localmente (Arduino IDE)

1. Clone o repositório:
   ```bash
   git clone https://github.com/gcromano/gs-edge.git
   ```
2. Abra o arquivo `rain_detector.ino` na Arduino IDE
3. A biblioteca **LiquidCrystal** já é nativa — nenhuma instalação extra necessária
4. Selecione a placa **Arduino Uno** e a porta correta
5. Clique em **Upload** (→)
6. Abra o **Serial Monitor** (9600 baud) para visualizar os logs de mudança de risco

---

##  Estrutura do Repositório

```
rain-detector-gs2026/
├── rain_detector.ino   # Código fonte Arduino/C++
├── diagram.json        # Diagrama do circuito (Wokwi)
└── README.md           # Este arquivo
```

---

##  Integrantes do Grupo


  Matheus Sá Teles de Souza RM 571719 
  Pedro Antônio Borges da Silva RM 572549 
  Guilherme Cunha Romano RM 569301 
  Guilherme Alvejan RM 570835 


---

##  Links

-  **Simulação Wokwi:** ( https://wokwi.com/projects/466057722132446209 )
-  **Repositório GitHub:** (https://github.com/gcromano/gs-edge.git)

---

*Projeto desenvolvido para a Global Solution 2026 — FIAP Engenharia de Software*# gs-edge
# gs-edge
