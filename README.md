#  Desafio DIO: Executando Tarefas Automatizadas com AWS Lambda e S3

##  Entendendo o Desafio
Este desafio tem como objetivo consolidar os conhecimentos adquiridos sobre **funções automatizadas na AWS**, utilizando **Lambda Functions** integradas ao **Amazon S3**.  
O projeto serve como uma oportunidade prática para demonstrar domínio nos conceitos apresentados durante as aulas, além de desenvolver habilidades de documentação técnica e versionamento de código.

---

##  Objetivos de Aprendizagem

Ao concluir este desafio, seremos capaz de:

- ✅ Aplicar conceitos teóricos em um ambiente prático de computação em nuvem.  
- ✅ Automatizar tarefas com **AWS Lambda** e **Amazon S3**.  
- ✅ Documentar processos técnicos de forma clara e estruturada.  
- ✅ Utilizar o **GitHub** como ferramenta para compartilhamento de documentação técnica e código.  

---

##  Passos Realizados

1. **Criação do Bucket S3**
   - Acesse o console da AWS.
   - Vá até o serviço **Amazon S3** e clique em **Create bucket**.
   - Configure nome, região e permissões (mantendo acesso restrito).
   - Faça upload de um arquivo de teste (ex: `data.json`).

2. **Criação da Função Lambda**
   - No console da AWS, acesse **Lambda > Create function**.
   - Escolha a opção **Author from scratch**.
   - Configure o **runtime** como `Python 3.x` ou `Node.js`.
   - Vincule uma **Execution Role** com permissão de acesso ao S3.

3. **Integração S3 → Lambda**
   - Dentro do bucket, vá em **Properties > Event notifications**.
   - Configure um **gatilho** para que a função Lambda seja executada automaticamente quando um novo arquivo for adicionado.

4. **Teste da Automação**
   - Faça upload de um novo arquivo no bucket S3.
   - Verifique os **logs no CloudWatch** para confirmar a execução da função.

---

##  Tecnologias Utilizadas

- **AWS Lambda**
- **Amazon S3**
- **AWS CloudFormation** (opcional)
- **CloudWatch Logs**
- **Git e GitHub**

---

##  Exemplo de Código Lambda (Python)

```python
import json
import boto3

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    for record in event['Records']:
        bucket = record['s3']['bucket']['name']
        key = record['s3']['object']['key']
        print(f"Arquivo {key} adicionado ao bucket {bucket}")
    return {
        'statusCode': 200,
        'body': json.dumps('Execução concluída com sucesso!')
    }
```
 ---
## Conclusão

Com este desafio, foi possível compreender de forma prática como automatizar tarefas na nuvem utilizando AWS Lambda e S3, reforçando os conceitos de event-driven architecture e serverless computing.
Além disso, o exercício promove a prática de documentação técnica e versionamento de código no GitHub, essenciais para a atuação profissional na área de Cloud Computing.
