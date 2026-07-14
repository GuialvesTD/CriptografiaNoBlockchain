# Criptografia no Blockchain: Implementações Práticas

Este repositório reúne notebooks desenvolvidos para demonstrar, de forma prática e didática, como algoritmos criptográficos contribuem para a segurança, a integridade, a autenticidade e a imutabilidade de sistemas Blockchain.

Os experimentos percorrem desde a função hash SHA-256 e o efeito avalanche até assinaturas digitais ECDSA, algoritmos pós-quânticos e a integração desses mecanismos em uma simulação simplificada de Blockchain.

## Objetivos do projeto

- Demonstrar o funcionamento da função hash SHA-256.
- Medir o efeito avalanche por meio da distância de Hamming.
- Explicar como hashes ajudam a detectar alterações em blocos.
- Gerar e verificar assinaturas digitais com ECDSA.
- Demonstrar que alterações em uma transação invalidam sua assinatura.
- Testar os algoritmos pós-quânticos ML-KEM-512 e ML-DSA-44.
- Comparar mecanismos criptográficos clássicos e pós-quânticos.
- Integrar hash, assinatura digital e encadeamento em um mini-Blockchain.

## Notebooks

| Arquivo | Conteúdo |
|---|---|
| `Etapa3_SHA256_Avalanche(1).ipynb` | Demonstração do SHA-256, cálculo da distância de Hamming, efeito avalanche, histograma textual e simulação do hash de um bloco. |
| `Etapa3CodigoCorrigida.ipynb` | Experimento complementar com 1.000 alterações de um único bit, análise estatística e geração de um histograma em alta resolução. |
| `Etapa4_ECDSA_Assinaturas(1).ipynb` | Geração de chaves ECDSA com a curva secp256k1, assinatura e verificação de transações, componentes `r` e `s` e detecção de adulterações. |
| `Etapa5_PQC_Kyber_Dilithium(1).ipynb` | Testes com ML-KEM-512, anteriormente conhecido como Kyber, e ML-DSA-44, anteriormente conhecido como Dilithium, incluindo corrupção de dados e benchmark simples. |
| `Etapa6_Blockchain_PQC_Integrado(1).ipynb` | Integração de SHA-256 e ML-DSA-44 em um mini-Blockchain com transações assinadas, encadeamento por hash e verificação de integridade. |

## Ordem recomendada de execução

1. `Etapa3_SHA256_Avalanche(1).ipynb`
2. `Etapa3CodigoCorrigida.ipynb`
3. `Etapa4_ECDSA_Assinaturas(1).ipynb`
4. `Etapa5_PQC_Kyber_Dilithium(1).ipynb`
5. `Etapa6_Blockchain_PQC_Integrado(1).ipynb`

O notebook `Etapa3CodigoCorrigida.ipynb` complementa a Etapa 3 com uma amostra maior e uma visualização gráfica mais detalhada.

## Conceitos abordados

### SHA-256 e efeito avalanche

O SHA-256 transforma uma entrada de tamanho variável em um resumo de 256 bits. Uma pequena mudança na mensagem de entrada tende a alterar aproximadamente metade dos bits do hash resultante. Esse comportamento é conhecido como efeito avalanche.

Nos notebooks da Etapa 3, a diferença entre hashes é medida pela distância de Hamming, que representa a quantidade de bits diferentes entre dois valores.

O experimento com 1.000 amostras apresentou resultado médio próximo de 128 bits alterados, equivalente a aproximadamente 50% do hash.

### Assinaturas digitais com ECDSA

A Etapa 4 utiliza o ECDSA com a curva secp256k1 para:

- gerar um par de chaves pública e privada;
- assinar uma transação com a chave privada;
- verificar a assinatura com a chave pública;
- representar a assinatura pelos componentes `r` e `s`;
- comprovar que qualquer alteração no conteúdo invalida a assinatura.

A serialização ordenada do JSON é utilizada para garantir que o mesmo conteúdo produza exatamente a mesma sequência de bytes durante a assinatura e a verificação.

### Criptografia pós-quântica

A Etapa 5 utiliza a biblioteca `pqcrypto` para demonstrar dois algoritmos:

- **ML-KEM-512:** mecanismo de encapsulamento de chave utilizado para estabelecer um segredo compartilhado.
- **ML-DSA-44:** mecanismo de assinatura digital pós-quântica utilizado para autenticar mensagens e transações.

Os testes demonstram:

- geração de pares de chaves;
- encapsulamento e desencapsulamento de segredo;
- assinatura e verificação de mensagem;
- alteração proposital de ciphertext;
- medição simplificada do tempo das operações.

Os tempos exibidos não representam um benchmark científico. Eles dependem do processador, do sistema operacional, da versão das bibliotecas e do ambiente de execução.

### Mini-Blockchain com assinatura pós-quântica

A Etapa 6 integra os seguintes componentes:

- SHA-256 para calcular o hash do bloco;
- ML-DSA-44 para assinar transações;
- referência ao hash do bloco anterior;
- verificação da assinatura;
- recálculo do hash;
- detecção de adulterações.

Ao alterar o valor de uma transação depois da assinatura, a validação falha, demonstrando a quebra de integridade e autenticidade.

## Requisitos

É possível executar os notebooks no Google Colab ou em um ambiente Jupyter local.

### Dependências principais

- Python 3
- Jupyter Notebook ou JupyterLab
- `matplotlib`
- `cryptography`
- `pqcrypto`

## Instalação local

Clone ou baixe os arquivos do projeto e crie um ambiente virtual.

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install notebook matplotlib cryptography pqcrypto
jupyter notebook
```

### Linux ou macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install notebook matplotlib cryptography pqcrypto
jupyter notebook
```

Depois que o Jupyter abrir no navegador, selecione o notebook desejado e execute as células na ordem em que aparecem.

## Execução no Google Colab

1. Acesse o Google Colab.
2. Selecione a opção para enviar um notebook.
3. Faça o upload do arquivo `.ipynb`.
4. Execute as células de cima para baixo.
5. Autorize a instalação das bibliotecas quando uma célula utilizar `pip`.

Os notebooks das Etapas 4, 5 e 6 já incluem células para instalar dependências quando necessário.

## Resultados esperados

### Etapa 3

- Dois textos muito semelhantes produzem hashes completamente diferentes.
- A distância de Hamming fica normalmente próxima de 128 bits.
- A mudança do `nonce` altera significativamente o hash do bloco.

### Experimento complementar da Etapa 3

- São realizadas 1.000 alterações de um único bit.
- São calculados mínimo, máximo, média, mediana e desvio-padrão.
- É gerado o arquivo `figura4_4.png` com o histograma das distâncias de Hamming.

### Etapa 4

- A assinatura da transação original é validada.
- A transação adulterada é rejeitada.
- A assinatura pode ser decomposta nos valores `r` e `s`.
- A transação assinada pode ser organizada em uma estrutura JSON.

### Etapa 5

- O segredo obtido pelo emissor é igual ao segredo recuperado pelo receptor.
- A corrupção do ciphertext produz um segredo diferente.
- A assinatura ML-DSA-44 é validada corretamente.
- São exibidos os tamanhos das chaves, do ciphertext e da assinatura.
- São calculados tempos médios de encapsulamento, desencapsulamento, assinatura e verificação.

### Etapa 6

- Uma transação assinada é inserida em um bloco.
- O bloco é validado com sucesso quando não há alterações.
- A adulteração do valor transferido invalida a assinatura.
- O encadeamento e o hash do bloco também são verificados.

## Estrutura simplificada do projeto

```text
.
├── Etapa3_SHA256_Avalanche(1).ipynb
├── Etapa3CodigoCorrigida.ipynb
├── Etapa4_ECDSA_Assinaturas(1).ipynb
├── Etapa5_PQC_Kyber_Dilithium(1).ipynb
├── Etapa6_Blockchain_PQC_Integrado(1).ipynb
├── figura4_4.png
└── README.md
```

O arquivo `figura4_4.png` é criado durante a execução do notebook `Etapa3CodigoCorrigida.ipynb` e pode não existir antes da primeira execução.

## Limitações

Este projeto possui finalidade acadêmica e educacional. A implementação apresentada não deve ser utilizada diretamente em produção.

A simulação não inclui:

- rede distribuída entre nós;
- mecanismo de consenso;
- mineração ou staking;
- carteira digital completa;
- armazenamento persistente;
- gerenciamento seguro de chaves;
- controle de acesso;
- proteção contra todos os tipos de ataques;
- otimizações de desempenho;
- regras econômicas ou validação completa de saldo.

Em uma aplicação real, as chaves privadas devem ser protegidas, os formatos de serialização devem ser rigorosamente definidos e as bibliotecas criptográficas devem ser mantidas atualizadas.

## Observações sobre reprodutibilidade

Alguns valores mudam a cada execução porque chaves, assinaturas, timestamps e alterações aleatórias são gerados durante os experimentos.

O notebook `Etapa3CodigoCorrigida.ipynb` utiliza uma semente aleatória fixa para tornar a análise estatística reproduzível. Ainda assim, resultados de desempenho podem variar entre máquinas.

## Contexto acadêmico

Os notebooks foram desenvolvidos como demonstrações computacionais relacionadas ao estudo:

**Criptografia no Blockchain: como algoritmos garantem a segurança e integridade**

O conjunto busca aproximar conceitos teóricos de segurança da informação de experimentos executáveis e verificáveis em Python.

## Uso

Material destinado a estudos, demonstrações acadêmicas e experimentos didáticos sobre criptografia aplicada ao Blockchain.
