# r1g0d.github.io

Portfólio interativo | Analista de Segurança da Informação Jr. | Pentester | Red Team

**Acesse:** https://r1g00d.github.io

## Sobre mim

Passei dois anos sustentando infraestrutura corporativa: redes, hardening, incidentes críticos. Agora estudo o outro lado, o de quem ataca, enquanto termino Engenharia de Software. Criei o TR1GG3R SIEM e me interesso por vulnerabilidades web, análise de logs e defesa ativa.

## O que tem no site

- Uma sequência de boot e um terminal que funciona de verdade. Se você não curte terminal, os botões embaixo fazem o mesmo.
- Um WAF simulado. Se você mandar SQLi, NoSQLi, XSS, LFI, RCE ou SSTI para o terminal, ele bloqueia e debocha.
- Um mini CTF com 3 flags. Digite `hint` para começar.
- Minha trilha de carreira contada como kill chain, a experiência como log e os projetos como findings de um relatório de pentest.
- As skills como saída de `nmap`.
- Português, inglês e espanhol.
- CSP restritiva no `index.html`.

## O que eu uso

- **Ofensiva e labs:** Kali Linux, Nmap, Burp Suite, Metasploit, OWASP Top 10, OSINT (Shodan, Sherlock, Maigret), TryHackMe, HackTheBox e PortSwigger Academy.
- **Defesa:** hardening, políticas de segurança lógica, análise de logs, IDS/WAF, resposta a incidentes e gestão de crises.
- **Redes e sistemas:** TCP/IP, DNS, DHCP, VPN, LAN/WLAN, Windows Server e Active Directory, PowerShell, Linux (Debian e Kali) e Bash.

## Projetos relacionados

- **TR1GG3R SIEM:** IDS/WAF/SIEM em Python puro, só com stdlib e SQLite. Detecta SQL Injection, XSS, Path Traversal, brute force e scanners como sqlmap, nikto, hydra e nmap. Bane IP automaticamente, limita requisições, manda alerta por e-mail e gera relatórios. https://github.com/r1g00d/trigger_siem
- **Singularidade:** minha ferramenta open source (MIT) que transforma suas notas em Markdown num mapa 3D, onde cada projeto é um buraco negro. Roda no navegador, em um único arquivo HTML, sem servidor e sem mandar nada para a nuvem. https://github.com/r1g00d/singularidade
- **Este portfólio:** o site que você está vendo, estático, com WAF simulado e mini CTF.

## Contato

- E-mail: r11gg0d@gmail.com
- LinkedIn: https://www.linkedin.com/in/jvrigo/
- GitHub: https://github.com/r1g00d
- TryHackMe: https://tryhackme.com/p/r11gg0d

## Como o site é feito

HTML, CSS e JavaScript puros. Sem framework e sem build.

```
index.html          estrutura e conteúdo
css/style.css       visual (os tokens ficam no topo)
js/main.js          boot, terminal, WAF, CTF e pedido de currículo
js/i18n.js          textos em inglês e espanhol
assets/             símbolo, fontes e textura
```

## Currículo

O PDF não fica no repositório nem no site, porque tem dados pessoais e eu levo a LGPD a sério. O botão "Solicitar currículo" abre um formulário, que chega no meu e-mail pelo web3forms, e eu respondo com o PDF anexado. Se você clonar o projeto, não coloque currículo em `assets/`.

---

`[EOF]` HACK THE PLANET! 🌎⚡
