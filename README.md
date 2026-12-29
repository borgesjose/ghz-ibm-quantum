# Estado GHZ em hardware quântico real (IBM Quantum)

Preparação do estado GHZ de três qubits, (|000⟩ + |111⟩)/√2, no processador `ibm_kingston` (Heron r2, 156 qubits). O resultado é comparado com a simulação ideal e com um modelo de ruído montado a partir da calibração do dispositivo.

Trabalho da unidade curricular Práticas em Computadores Quânticos, da especialização em Computação Quântica do SENAI CIMATEC.

## Resultado

| Métrica | Ideal | Previsão com ruído | Hardware |
| --- | --- | --- | --- |
| P(000) + P(111) | 1 | 0,982 | **0,944** |
| P(000) + P(111), circuito não adaptado à topologia | 1 | 0,977 | **0,946** |
| Fidelidade GHZ | 1 | 0,974 | **0,930** |
| Mermin | 4 | 3,86 | **3,667** |

- **Há emaranhamento genuíno dos três qubits:** a fidelidade passa de 0,5 e o valor de Mermin passa do limite clássico de 2.
- **Adaptar o circuito à topologia reduziu as portas CZ de 5 para 2**, mas não trouxe ganho mensurável: a diferença entre as versões é menor que a incerteza estatística.
- **O hardware errou mais do que a calibração previa.** O excesso está nos qubits 109 e 129, e a causa não foi identificada.

![Contagens na base Z](resultados/histograma_base_z.png)

Foi feita uma única execução, em um só trio de qubits (109–118–129) e sem mitigação de erros.

## Como executar

Testado com Python 3.12.

```
pip install -r requirements.txt
cd codigos
jupyter notebook ghz_ibm_quantum.ipynb
```

O notebook usa as contagens já salvas em `resultados/`, então roda sem conta na IBM.

### Repetir no hardware

É preciso ter uma conta na [IBM Quantum](https://quantum.cloud.ibm.com) com uma instância chamada `open-instance` (ou ajustar o nome no código).

1. Mova `job.json` e `contagens_hardware.json` para fora de `resultados/`. Enquanto existirem, nada é reenviado.
2. Na seção 5, use `CONFIGURAR_CONTA = True` na primeira vez e cole a chave de API no campo oculto. Ela fica em `~/.qiskit`, fora do repositório.
3. Use `ENVIAR = True` e rode o notebook. Se o job ficar na fila, rode de novo a célula que busca o resultado.

As análises em texto se referem à execução de 27/12/2026 e não mudam com novos dados.

## Conteúdo

- `codigos/`: notebook com o circuito, a execução e a análise
- `evidencias/`: calibração do `ibm_kingston` usada na escolha dos qubits
- `resultados/`: identificação do job, contagens do hardware e histogramas
- `relatorio/`: notebook em PDF

## Autor

José Borges do Carmo Neto ([@borgesjose](https://github.com/borgesjose))
