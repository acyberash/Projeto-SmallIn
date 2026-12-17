<div align="center">

🛡️ Simulação educacional de comprometimento de um sistema corporativo encadeado: OSINT -> Brute Force -> Exfiltração -> Spear Phishing. Finalizando com resposta forense.

<p>
<a href="#resumo">Resumo</a> &nbsp;|&nbsp;
<a href="#objetivo">Objetivo</a> &nbsp;|&nbsp;
<a href="#contexto">Contexto</a> &nbsp;|&nbsp;
<a href="#metodologia">Metodologia</a> &nbsp;|&nbsp;
<a href="#conclusão">Conclusão</a>
</p>

<p>
<img src="https://img.shields.io/badge/Kali_Linux-Atacante-557C94?logo=kalilinux&logoColor=white&labelColor=2C3E50" alt="Kali Linux">
<img src="https://img.shields.io/badge/Metasploitable_2-Vítima-red?labelColor=2C3E50" alt="Metasploitable 2">
<img src="https://img.shields.io/badge/Rede-Host--Only-yellow?labelColor=2C3E50" alt="Rede Host-Only">
<img src="https://img.shields.io/badge/Propósito-Educacional-blue?labelColor=2C3E50" alt="Educacional">
<img src="https://img.shields.io/badge/Licença-MIT-purple" alt="Licença">
</p>

</div>

---

⚠️ Aviso Legal e Ético
> DISCLAIMER: Todos os dados e informações utilizados neste projeto são fictícios. E todos os testes foram executados em laboratórios seguros e de minha propriedade. Nenhuma técnica aqui documentada deve ser aplicada a organizações ou sistemas reais sem autorização explícita!

---

## 📋 Resumo

O projeto consiste em um atacante que acessa a página da uma empresa fictícia, nova e de pequeno porte, a "Small In" na plataforma LinkedIn em busca da aba de colaboradores.

O atacante realiza o comprometimento encadeado: OSINT -> Brute Force -> Exfiltração -> Spear Phishing. E a equipe forense finaliza trazendo respostas quanto ao incidente.

O atacante consegue acesso com as credenciais do próprio CEO que não mudou a senha inicial padrão e também pelo fato da empresa usar credenciais "lógicas" e consequentemente frágeis. Após conseguir acesso ele tenta escalabilidade de privilégios, acessa e baixa arquivos sensíveis que contém informações da empresa e dos seus colaboradores. Posteriormente o hacker utiliza destes dados para fazer phishing.
Já a equipe forense ao perceber um comportamento estranho no sistema corporativo entra em contato com o CEO para saber se é ele mesmo quem está realizando os acessos, ao receber uma resposta negativa os técnicos começam um processo de busca e respostas forense e ao finalizar solicitam uma reunião geral com os colaboradores sinalizando o acontecimento e também conscientizam-os dos cuidados que deverão tomar dali em diante para evitar novos incidentes corporativos e pessoais.

Palavras-chave: OSINT, Brute Force, Phishing, Forense, Kali Linux, Metasploitable 2.

## 🎯 Objetivo

De modo geral, o objetivo deste projeto é demonstrar como qualquer pessoa, independente de nível hierárquico, escolaridade, etc. Pode ser vítima de um ataque e que apenas uma credencial fraca pode comprometer toda uma organização. E de maneira específica:

1. Reproduzir a coleta de informações a partir de dados públicos (OSINT);
2. Construir wordlists baseando-se no próprio alvo;
3. Executar Brute Force contra o SSH;
4. Exfiltrar dados confidenciais silenciosamente;
5. Envio de Phishing com os dados coletados;
6. Investigação forense;
7. Conscientização e cuidados contra "Risco Humano"

## 📝 Contexto

Small In é uma empresa brasileira, ainda muito jovem, com apenas 5 anos de mercado. Entretanto, apesar de sua pouca "idade" a empresa se desenvolveu bem e agora conta com um número de colaboradores e clientes considerável. 
Apesar de todas as informações sobre ataques cibernéticos, segurança de dados, responsabilidades das empresas e afins. A gestão da empresa deduziu que ainda não era hora de investir mais no time e nos recursos de segurança da empresa. 
Enquanto isso, um hacker fez apenas um verificação da página da empresa e de forma muito simples conseguiu não apenas dados públicos, como também enxergou padrões de email, nomes, entre outros. E utilizando ferramentas como Medusa, Nmap, Metasploit, dentre outros o atacante conseguiu não apenas descobrir as credenciais do CEO, como também acessou e baixou arquivos confidencias.
Mesmo a empresa agindo consideravelmente rápido após a invasão, visando mitigar os riscos e danos maiores. Eles não conseguiram evitar a quebra na reputação da empresa, prejuízos financeiros, além de uma quantidade inumerável de Phishing contra os colaboradores. 

## 🔬 Metodologia

A arquitetura do laboratório:

UTM:
    
    Kali Linux (Atacante) | Metasploitable2 (Vítima)

Rede:
    
    Host-Only. Além de criar uma rede "lab-teste" exclusiva para as máquinas usadas.

Snapshots e Backups: 
    
    Feitos antes dos testes começar.

[OSINT](evidencias/01-OSINT)

Foi criada uma página fake do LinkedIn, porém na plataforma real existe esta aba e muitos hackers (Éticos ou não) utilizam dela para encontrar colaboradores, informações da empresa, etc. A busca foi feita sem utilizar nenhuma ferramenta OSINT, pois o nosso atacante já tinha um prévio conhecimento da empresa e do que estava buscando.

<p align="center">
  <img src="midia/LinkedIn-Fake.jpg" alt="Página fictícia do LinkedIn da Small In" width="700">
</p>

[Wordlists](evidencias/02-Wordlists)

As wordlists de users e senhas foram criadas considerando o padrão de nomes de usuário e senhas que a maioria das organizações usam e os que estavam no perfil público da empresa vítima. Elas são simples pois se trata de um projeto educacional.

<p align="center">
  <img src="midia/Wordlists.jpeg" alt="Wordlists de usuários e senhas" width="700">
</p>

[BruteForce](evidencias/03-BruteForce)

O brute force foi realizado utilizando as ferramentas do Kali Linux: Metasploit, Medusa e Hydra.

<p align="center">
  <img src="midia/BruteForce.jpg" alt="Saída do brute force SSH (Medusa/Hydra/Metasploit)" width="700">
</p>

[Exfiltração](evidencias/04-Exfiltracao)

Após acessar a máquina da vítima o atacante baixou todos os documentos confidenciais que conseguiu acessar.

<p align="center">
  <img src="midia/Exfiltracao.jpg" alt="Arquivos confidenciais exfiltrados" width="700">
</p>

[Phishing](evidencias/05-Phishing)

Algum tempo depois do incidente na empresa, os colaboradores começaram a receber emails maliciosos e que continham os seus dados pessoais.

[Forense](evidencias/06-Forense)

A equipe conseguiu verificar termos pesquisados pelo atacante, dados e pastas acessadas, horário. E mediante a isso eles tomaram iniciativas de deixar o sistema mais seguro, além de orientar os colaboradores a alterar a senha inicial e utilizar senhas mais fortes e que não contenham informações óbvias dos mesmos.



## ⌛️ Conclusão

Como visto, uma simples informação pública e não mudar senhas padrão pode comprometer sistemas e organizações. Mas antes da ação, acho interessante pensar um "passo" antes. Ainda que pareça óbvio, é extremamente necessário que as organizações invista em segurança cibernética, considerando sistemas, dispositivos, profissionais realmente bons e, além disso, invista em conscientização de todos os colaboradores, independente de setor e nível hierárquico. Pois é exatamente a informação que todo mundo acha irrelevante que abre portas para grandes prejuízos e dores de cabeça. 
Pra mim, o fator humano é a principal "porta" que deve ser protegida e conscientizada regularmente priorizando sempre informações atualizadas e coerentes. Pois, se a mentalidade muda, tudo muda!
