# Projeto-pratico-para-compreender-Ransomware-Keylogger-e-defesas
<div data-importer="socials" align="center">
<a href="https://github.com/contatolucsooares/Projeto-pratico-para-compreender-Ransomware-Keylogger-e-defesas/blob/main/README.md" target="_blank" rel="noopener noreferrer">
<img width="4128" height="1024" alt="Gemini_Generated_Image_28pm4328pm4328pm" src="https://github.com/user-attachments/assets/555d02c8-ef54-443d-af8d-667967e6cc5a" />
</div>

<div data-importer="socials" align="center">
  <a href="https://www.instagram.com/lucsooares/" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/static/v1?message=Instagram&logo=instagram&label=&color=E4405F&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="instagram logo"  />
  <a href="https://www.linkedin.com/in/lucas-soares-29a888297/" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="60" alt="linkedin logo"  />
</div>


<div data-importer="profile-views" align="center">
  <img data-importer="profile-views" src="https://visitor-badge.laobi.icu/badge?page_id=contatolucsooares.contatolucsooares&"  />
</div>
⚠️ O conteúdo deste repositório foi desenvolvido exclusivamente para fins educacionais e de aprendizado prático em ambiente controlado. O uso não autorizado dessas técnicas em sistemas de terceiros é ilegal.
</br>
</br>
Este projeto prático tem como objetivo apresentar o funcionamento do Ransomware e Keylogger. Vamos mostrar na prática como essas ameaças digitais funcionam, como capturam ou sequestram dados, e principalmente como podemos detectar, mitigar e nos proteger delas no mundo real.
</br>
</br>
O ransomware é um tipo de software malicioso (malware) projetado para sequestrar dados ou o acesso a um sistema de computação. Ao infectar um dispositivo, ele criptografa os arquivos da vítima ou bloqueia o uso do sistema, exigindo o pagamento de um resgate (geralmente em criptomoedas) em troca da chave de descriptografia.
</br>
</br>
O keylogger (registrador de teclas) é uma tecnologia de monitoramento criada para capturar e registrar secretamente cada tecla pressionada em um computador ou dispositivo. É amplamente utilizado por cibercriminosos para espionagem e roubo de dados.
</br>
</br>
Requisitos:
</br>
</br>
Visual Studio Code
</br>
</br>
Vamos explorar o funcionamento de um Ransomware e o primeiro passo é criar um ambiente. 
</br>
</br>
Crie uma pasta principal no seu sistema operacional e abra no VS Code. Em seguida, crie um diretório chamado teste_files contendo dois arquivos de texto: senhas.txt e arquivos_confidenciais.txt. Por fim, insira dados fictícios dentro desses arquivos para que possam ser utilizados como alvo no nosso teste de criptografia.
</br>
</br>
<img width="1912" height="1015" alt="image" src="https://github.com/user-attachments/assets/78341b52-42f9-4a69-bf0b-1c533b0bcf6d" />
</br>
</br>
Avançaremos para a criação do script em Phyton de criptografia. Crie um novo arquivo chamado ransomware.py na pasta do projeto. Esse código terá como função simular a ação de um ransomware, aplicando a criptografia aos arquivos de teste gerados na etapa anterior. E vamos digitar o código.
</br>
</br>
<img width="1906" height="1018" alt="image" src="https://github.com/user-attachments/assets/35696fe6-63f8-4e64-9b65-3dc1ee831dc2" />
</br>
</br>
O script pode ser visualizado no aquivo "ransomware.py"
<pre>
https://github.com/contatolucsooares/Projeto-pratico-para-compreender-Ransomware-Keylogger-e-defesas/blob/main/ransomware.py
</pre>
</br>
</br>
Ao executar o script, todos os dados serão criptografados:
</br>
</br>
python .\ransoware.py 
</br>
</br>
<img width="1906" height="1013" alt="image" src="https://github.com/user-attachments/assets/444e811b-dd9a-44e1-b2a6-dcb6b573ddac" />
</br>
</br>
Agora vamos fazer o papel inverso, retirar a criptografia. Primeiro passo será criar o arquivo descriptografar.py.
</br>
</br>
Após a criação do arquivo vamos digitar o código:
<pre>
https://github.com/contatolucsooares/Projeto-pratico-para-compreender-Ransomware-Keylogger-e-defesas/blob/main/descriptografar.py
</pre>
<img width="1910" height="1016" alt="image" src="https://github.com/user-attachments/assets/cc6d6a79-09cc-40cd-89a1-5bd2c21b353a" />
</br>
</br>
Para executar o código para retirar a criptografia vamos utilizar:
<pre>
python .\descriptografar.py
</pre>
<img width="1912" height="1006" alt="image" src="https://github.com/user-attachments/assets/d579c15d-503a-4a82-af85-876c0b870af8" />
</br>
</br>
</br>
</br>
Vamos explorar o funcionamento de um Keylogger e o primeiro passo é criar um ambiente. 
</br>
</br>
Crie uma pasta principal no seu sistema operacional e abra no VS Code. Em seguida, crie um arquivo keylogger.py e vamos criar o script:
</br>
</br>
<pre>
https://github.com/contatolucsooares/Projeto-pratico-para-compreender-Ransomware-Keylogger-e-defesas/blob/main/keylogger.py
</pre>
</br>
</br>
<img width="1907" height="1016" alt="image" src="https://github.com/user-attachments/assets/481b991f-ca97-4a7b-9a49-3afaefd35900" />
</br>
</br>
Para rodar o script vamos utilizar o código abaixo:
<pre>
python .\keylogger.py
</pre>
</br>
Com o script rodando, tudo que estiver digitando será salvo no log.txt
</br>
</br>
<img width="1916" height="1075" alt="image" src="https://github.com/user-attachments/assets/85de8812-380d-445f-823c-f846c92ae0cf" />
</br>
</br>
Agora vamos tornar o nosso script invisível para o usuário. O procedimento é muito simples, vamos editar o arquivo de keylogger.py para keylogger.pyw. No Windows, a extensão .pyw é usada para scripts Python que devem ser executados em segundo plano sem abrir a janela preta do terminal (prompt de comando).
Enquanto arquivos .py o terminal (prompt de comnado) é aberto e fica muito visível a execução do script. 
</br>
</br>
O próximo passo consiste em automatizar o envio remoto dos dados capturados para o e-mail do atacante. Para realizar esse teste, utilizaremos uma conta de e-mail de secundaria com as seguintes configurações:
</br>
</br>
Ativar a autenticação de dois fatores (2FA) nas configurações de segurança da conta;
</br>
</br>
Gerar uma senha de app: acessar myaccount.google.com/apppasswords e criar uma senha exclusiva para o script em Python;
</br>
</br>
Instalar a dependência necessária: executar o comando pip install secure-smtplib no terminal do VS Code.
</br>
</br>
Com o ambiente configurado, partiremos para a criação do novo script responsável pelo envio: nome keylogger_email.py
</br>
</br>
<pre>
https://github.com/contatolucsooares/Projeto-pratico-para-compreender-Ransomware-Keylogger-e-defesas/blob/main/keylogger_email.py
</pre>
</br>
</br>
<img width="1907" height="1017" alt="image" src="https://github.com/user-attachments/assets/0eecd220-acc7-4217-927b-441d4d4e9b44" />
</br>
</br>
Para executar o script vamos utilizar o comando:
<pre>
python .\keylogger_email.py
</pre>
Agora tudo que for digitado será enviado para o e-mail teste de forma automática. 
</br>
</br>
Com essas demostrações podemos compreender que a maior parte dos ataques cibernéticos não começa com invasões complexas, mas com um simples clique por distração ou pressa. Tanto no uso pessoal quanto no ambiente corporativo, a prevenção diária é a barreira mais eficaz contra ameaças silenciosas e destrutivas.
</br>
</br>
As principais ameaças escondidas em um clique
Ransomware (Sequestro de Dados): Um programa malicioso que criptografa todos os seus arquivos, sistemas e servidores, tornando-os inacessíveis. Os criminosos exigem um pagamento de resgate para liberar o acesso sem garantia de devolução, o que pode paralisar completamente as operações de uma empresa ou apagar anos de arquivos pessoais.
</br>
</br>
Keylogger (Espião de Teclado): Uma ameaça silenciosa que registra tudo o que você digita. Sem que você perceba, ele captura senhas bancárias, acessos ao e-mail corporativo, dados de clientes e conversas privadas, enviando tudo diretamente para invasores.
</br>
</br>
E o melhor conselho é:
Desconfie de links e anexos, mesmo de conhecidos: Golpistas usam técnicas de engenharia social para criar senso de urgência (como "Boleto vencido", "Comprovante de pagamento", "Atualização cadastral obrigatória" ou "Você foi marcado em uma foto"). Antes de clicar, passe o mouse sobre o link para verificar o endereço real e confirme a autenticidade do envio por outro canal (como uma ligação ou mensagem direta).
</br>
</br>
Atenção redobrada a arquivos compactados e executáveis: Evite abrir anexos inesperados com extensões como .zip, .rar, .exe, .bat, .scr ou documentos do Office que pedem para "Habilitar Conteúdo" ou "Habilitar Macros".
</br>
</br>
Mantenha o antivírus ativo e atualizado: Nunca desative a proteção em tempo real do seu antivírus ou do firewall para instalar programas ou abrir arquivos. Verifique regularmente se a ferramenta está operando corretamente e sem alertas pendentes. No ambiente corporativo, nunca tente burlar as políticas de segurança da equipe de TI.
</br>
</br>
Mantenha sistemas e navegadores atualizados: As atualizações corrigem falhas de segurança críticas que os invasores exploram automaticamente.
</br>
</br>
