# S-Cyber — distribuição oficial

Este repositório guarda **apenas** o que os computadores dos clientes precisam baixar do S-Cyber:

- os **instaladores** oficiais para Windows, na página **[Releases](../../releases)**;
- as **listas assinadas** de licenças (`licencas/*.scsig`): administradores, revogações e
  credenciamentos. O S-Cyber instalado as baixa sozinho para conferir licenças e certificados.

Não há código-fonte aqui.

## Instalar

1. Em **[Releases](../../releases)**, baixe o `SCyberPM-Setup-<versão>.exe` e o `SHA256SUMS.txt` da versão mais recente.
2. Confira a integridade no PowerShell:
   `Get-FileHash .\SCyberPM-Setup-<versão>.exe -Algorithm SHA256`. O resultado tem de ser igual ao do `SHA256SUMS.txt`.
3. Dê dois cliques no instalador, leia e aceite os Termos de Uso e a Política de Privacidade.
4. Na primeira abertura, clique em **Enviar pedido por e-mail** para pedir a ativação.

O instalador ainda não tem assinatura de código: se o Windows mostrar "O Windows protegeu o computador",
clique em **Mais informações** e depois em **Executar assim mesmo**, só se o SHA-256 conferir.

## Sobre as listas assinadas

Cada lista é assinada com o certificado de um administrador do S-Cyber e vale no máximo 30 dias. O
programa recusa qualquer lista adulterada, vencida ou mais antiga do que a que já conhece. Os arquivos
são copiados para cá automaticamente a cada publicação: não os altere à mão.

## Licença e contato

O S-Cyber é software proprietário, com todos os direitos reservados aos seus titulares (Leonídio Alves de
Moraes Junior, Daniel Otavio de Lima Medrado e Gabriel Silveira Lima). Os arquivos deste repositório
servem só para instalar e usar o programa nos termos da licença de ativação e dos Termos de Uso.

Suporte e pedidos de ativação: **scybersuporte@gmail.com**
