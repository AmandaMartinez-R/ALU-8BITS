# 🧠 Unidade Lógica e Aritmética (ULA) de 8 bits

🎬 **Vídeo explicativo:** https://youtu.be/l1N0KwGdIC0

---
![imagem da alu completa](../ALU-8BITS/assets/ALU-completa.png)

<p align="center">AlU Completa - Desenvolvida pelo autor, 2026</p>
# Introdução

A Unidade Lógica e Aritmética (ULA) é um dos principais componentes de um processador, responsável por executar operações matemáticas e lógicas fundamentais.

Neste projeto, foi implementada uma ULA de 8 bits utilizando o simulador Digital, com o objetivo de compreender como essas operações são realizadas em nível de hardware, através de portas lógicas e circuitos combinacionais.

---

# Visão Geral do Projeto

A ULA desenvolvida realiza 6 operações principais:

- Soma  
- Subtração  
- AND  
- XOR  
- Shift Left  
- Shift Right  

A seleção da operação é feita por um sinal de controle de 3 bits (OP), permitindo até 8 combinações possíveis.

---

# Arquitetura da ULA

A estrutura da ULA é composta por:

- Entrada A (8 bits)  
- Entrada B (8 bits)  
- Seletor OP (3 bits)  
- Multiplexador (MUX)  
- Saída final (8 bits)  

 **Conceito importante:**

Todas as operações são calculadas simultaneamente, e o MUX seleciona qual resultado será enviado para a saída.

---

# Componentes Fundamentais

## Full Adder

O Full Adder é o bloco base do somador.

### Entradas:
- A  
- B  
- Cin (carry in)

### Saídas:
- S (soma)  
- Cout (carry out)

### Funcionamento:

**S = A ⊕ B ⊕ Cin**  
**Cout = (A AND B) OR (Cin AND (A XOR B))**

---

# Operações Aritméticas

## Somador de 8 bits

### Funcionamento:

O somador é construído com 8 Full Adders em cascata.

- Cada estágio soma 1 bit
- O carry é propagado entre os estágios

### Exemplo:

A:   00101010 (42)
B:   00010100 (20)

S:   00111110 (62)

### Observação:

- Cin inicial = 0  
- Cout final pode indicar overflow (não utilizado)

---

## Subtração (Complemento de 2)

### Conceito:

A subtração é feita usando:

**A - B = A + (~B + 1)**

### Etapas:

1. Inverter B (~B)  
2. Somar 1 (Cin = 1)  
3. Somar com A  


### Exemplo:

A:   01100100 (100)
B:   00001010 (10)

~B:  11110101

+1: 1

**Resultado**: 01011010 (90)

___

# Operações de Deslocamento

## Shift Left

### Funcionamento:

- Bits deslocam para a esquerda  
- Insere 0 à direita  
- Descarta o bit mais significativo  

### Equivalência:

Multiplicação por 2

### Exemplo:

**A:** 00000110 (6)
**Shift L:** 00001100 (12)


## Shift Right

### Funcionamento:

- Bits deslocam para a direita  
- Insere 0 à esquerda  
- Descarta o bit menos significativo  

### Equivalência:

Divisão por 2

### Exemplo:

**A:** 00000110 (6)
**Shift R:** 00000011 (3)

---

# Operações Lógicas

## AND

### Conceito:

Retorna 1 apenas quando ambos os bits são 1.


### Exemplo:

**A:** 11110000 (240)
**B:** 00111100 (60)

**AND:** 00110000 (48)

---

## XOR

### Conceito:

Retorna 1 quando os bits são diferentes.


### Exemplo:

**A:** 11001100 (204)
**B:** 10101010 (170)

**XOR:** 01100110 (102)

---

# Circuito Seletor (MUX)

### Funcionamento:

Foi utilizado um multiplexador 8:1 de 8 bits.

Ele seleciona qual operação será exibida na saída com base no valor de OP.


### Tabela de seleção:

| OP | Operação |
|----|--------|
| 000 | Soma |
| 001 | Subtração |
| 010 | AND |
| 011 | XOR |
| 100 | Shift Left |
| 101 | Shift Right |
| 110 | Não utilizado |
| 111 | Não utilizado |


### Observação importante:

Entradas não utilizadas foram conectadas ao GND para evitar comportamento indefinido.

---

# Operações Não Implementadas

## Multiplicação

Baseada em:

- Produtos parciais (AND)
- Deslocamentos (shift)
- Soma dos resultados

### Conceito Geral

A multiplicação em sistemas digitais é baseada no mesmo princípio da multiplicação decimal tradicional: a soma de produtos parciais.

No contexto binário, a operação se torna mais simples, pois cada bit do multiplicador só pode assumir dois valores: 0 ou 1.

- Quando o bit é 0 → o produto parcial é 0  
- Quando o bit é 1 → o produto parcial é o próprio número  

Cada produto parcial é então deslocado (shift) de acordo com a posição do bit e somado aos demais.

---

### Funcionamento no Hardware

A multiplicação pode ser implementada utilizando três elementos principais:

- Portas AND → para gerar produtos parciais  
- Deslocamentos (shift) → para alinhar os bits corretamente  
- Somadores → para somar os resultados  

O processo segue as etapas:

1. Cada bit de B multiplica todos os bits de A (usando AND)
2. O resultado é deslocado conforme a posição do bit em B
3. Todos os resultados são somados

---

### Exemplo Prático

**Multiplicação:**

A = 0110 (6)
B = 0011 (3)

**Passo a passo:**
Bit B0 = 1 → 0110 (A)
Bit B1 = 1 → 0110 << 1 = 1100
Bit B2 = 0 → 0000
Bit B3 = 0 → 0000

**Soma:**
0110
+1100

*10010 (18)*

---

### Interpretação

A multiplicação binária pode ser vista como: multiplicação = soma repetida + deslocamento

---

### Intuição

Cada linha da multiplicação representa uma “cópia” do número A, deslocada e somada quando necessário.

Isso torna a operação altamente adequada para implementação em hardware, pois utiliza apenas operações simples e repetitivas.

---

### Observações

- O resultado pode ter mais bits que os operandos (overflow)
- Em ALUs simples, a multiplicação pode ser limitada (ex: 4x4 bits)
- O custo em hardware é maior que soma e operações lógicas

---

## Divisão

Baseada em:

- Subtrações sucessivas  
- Comparações  
- Deslocamento de bits  

### Conceito Geral

A divisão em sistemas digitais é baseada no princípio de subtrações sucessivas e comparação de valores.

O objetivo é determinar quantas vezes o divisor cabe dentro do dividendo, enquanto se constrói o resultado (quociente) bit a bit.

---

### Funcionamento no Hardware

A divisão binária geralmente utiliza:

- Subtrator  
- Comparador  
- Registradores (para armazenar valores)  
- Deslocamentos (shift)  

O processo básico é:

1. Comparar o dividendo com o divisor  
2. Se o dividendo for maior ou igual:
   - Subtrair o divisor  
   - Registrar 1 no quociente  
3. Caso contrário:
   - Registrar 0  
4. Deslocar os bits e repetir o processo  

---

### Exemplo Prático

**Divisão:**
A = 8 (1000)
B = 2 (0010)

**Passo a passo:**

8 ÷ 2

8 - 2 = 6 → quociente = 1
6 - 2 = 4 → quociente = 2
4 - 2 = 2 → quociente = 3
2 - 2 = 0 → quociente = 4

**Resultado:**
Quociente = 4 (0100)
Resto = 0


### Interpretação

A divisão pode ser entendida como: divisão = subtração repetida


### Intuição

Enquanto a multiplicação “expande” um número (soma repetida), a divisão faz o contrário: reduz o número por subtrações sucessivas.


### Observações

- A divisão é mais complexa que a multiplicação em hardware  
- Pode exigir mais ciclos (não é tão direta quanto soma)  
- Pode gerar resto, além do quociente  
- Em ALUs simples, geralmente não é implementada completamente  


### Conclusão

A divisão binária, apesar de conceitualmente simples, é mais custosa em termos de implementação, pois envolve controle de fluxo, comparações e múltiplas operações sequenciais.

---

# Testes e Validação

Foram realizados testes com valores conhecidos:

---

## Exemplo geral:

A = 6
B = 3

| Operação | Resultado |
|--------|--------|
| Soma | 9 |
| Sub | 3 |
| AND | 2 |
| XOR | 5 |
| Shift L | 12 |
| Shift R | 3 |

---

# Melhorias e Otimizações

- Uso de barramentos para organização  
- Modularização em blocos  
- Reutilização do somador no subtrator  
- Uso de MUX único  

---

# Conclusão

Este projeto permitiu compreender, na prática, como operações fundamentais são implementadas em nível de hardware.

A construção da ULA evidenciou conceitos importantes como:

- Propagação de carry  
- Complemento de dois  
- Operações bit a bit  
- Controle por multiplexação  

A abordagem modular tornou o circuito mais organizado, reutilizável e didático.

---