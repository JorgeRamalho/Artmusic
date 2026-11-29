# ArtMusic

Loja demonstrativa de instrumentos musicais premium para músicos de todas as gerações.

🌐 **Site:** [https://artmusic.vercel.app/](https://artmusic.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Artmusic](https://github.com/JorgeRamalho/Artmusic)

## Sobre

A ArtMusic é uma vitrine de instrumentos para quem toca, produz ou está começando. O visitante encontra o equipamento por família de instrumento e por década, do vinil ao streaming, e pode se inscrever no clube de assinatura ou no cadastro da loja.

## Funcionalidades

- Catálogo em seis categorias: cordas, sopro, percussão, teclados, DJ e eletrônicos, áudio e estúdio
- Linha do tempo musical dos anos 1960 aos anos 2000
- Depoimentos de embaixadores por estilo e geração
- Clube Instrumento Surpresa, com escolha de estilo, plano e validação do formulário no navegador
- Cadastro com máscara de telefone, conferência de senha, idade mínima de 16 anos e aceite dos termos
- Menu para celular, rolagem suave e páginas de Termos de Uso e Política de Privacidade

## Tecnologias

- HTML, CSS e JavaScript
- GitHub Pages, para publicar o site
- Netlify Forms, para o envio dos formulários de surpresa e cadastro
- Python 3, nos scripts de auditoria de imagens e de verificação do site

## Como executar

Não há `package.json`. O site é estático: clone o repositório e sirva a pasta na sua máquina.

```bash
git clone https://github.com/JorgeRamalho/Artmusic.git
cd Artmusic
python -m http.server 8080
```

O site abre em `http://localhost:8080`. Também dá para abrir o arquivo `index.html` direto no navegador. Os formulários são validados no próprio navegador; o envio remoto só ocorre em um domínio da Netlify.

## Estrutura do projeto

A documentação complementar está em [`docs/`](docs/).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página principal da loja |
| `css/styles.css` | Estilos e layout |
| `js/main.js` | Menu, rolagem e validação dos formulários |
| `pages/` | Termos de Uso e Política de Privacidade |
| `assets/images/` | Imagens usadas no site |
| `docs/` | Documentação extra |
| `scripts/` | Auditoria de imagens e verificação do site |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
