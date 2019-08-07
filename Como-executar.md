# Como executar

1. Instalar o AWS CLI: https://s3.amazonaws.com/aws-cli/AWSCLI64.msi

2. Instalar o node 8: https://nodejs.org/dist/latest-v8.x/win-x64/node.exe

3 Instalar o framework serverles: `npm i -g serverless`

3. Criar uma conta na AWS. Rodar como administrador no cmd: https://portal.aws.amazon.com/billing/signup

4. Adicionar o ID da conta AWS em uma variável de ambiente. Rodar como administrador no cmd: 
`setx AWS_ACCOUNT_PERSONAL <ID DA CONTA>`

![](https://i.imgur.com/xpgRFxy.png)

5. Criar uma credencial de acesso programático no Amazon IAM.

![](https://i.imgur.com/GM1T3uf.png)

![](https://i.imgur.com/yHi48Ue.png)

![](https://i.imgur.com/zD4oxdb.png)

![](https://i.imgur.com/7QpwhTy.png)

Next e Finish

![](https://i.imgur.com/w7JQ8sF.png)

6. Configurar credencial AWS o cmd: `aws configure --profile personal`.

![](https://i.imgur.com/z8AxfNq.png)

7. Criar os seguintes buckets no Amazon S3: `am-resources-bucket-dev` e `am-serverless-bucket-dev`.

![](https://i.imgur.com/bueU27v.png)

8. Clonar este repositório

9. Entrar na pasta resources, abrir o cmd e digitar `npm run deploy`

![](https://i.imgur.com/2Sb2Z5E.png)

10. Entrar na pasta serverless, abrir o cmd e digitar `npm run deploy` (provavelmente encontrará erro)

