# Teste de Perfil Sensorial (VAC) — Visual, Auditivo e Cinestésico

Aplicação web interativa desenvolvida em arquivo único (HTML, CSS e JavaScript) para identificar qual canal sensorial predomina na sua forma de perceber o mundo, aprender e se comunicar: **Visual**, **Auditivo** ou **Cinestésico**.

---

## Origem das Questões e Créditos

As **30 afirmações** utilizadas neste questionário foram retiradas do **Capítulo 2** do livro:

> ***Pais imaturos, filhos deprimidos e inseguros***  
> **Autora:** Tania Queiroz

Este projeto foi criado com fins pessoais e educacionais, sem finalidade comercial, com o objetivo de transformar o teste proposto na leitura em uma experiência digital prática e interativa. Todos os direitos sobre o conteúdo original da obra pertencem à autora e à editora.

### Adaptações feitas na versão digital
* **Correção na lógica de cálculo:** No livro, as 30 afirmações estão divididas em 3 blocos de 10 (Visual, Auditivo e Cinestésico). Nesta versão, a pontuação é somada **separadamente por categoria**, garantindo que o resultado reflita corretamente o canal predominante (incluindo detecção de perfis mistos ou equilibrados).
* **Embaralhamento automático:** As perguntas são embaralhadas a cada nova tentativa (algoritmo *Fisher-Yates*) para evitar que o padrão dos blocos influencie as respostas.
* **Dois modos de resposta:** Além do formato original (**Sim / Não**), foi adicionado o **Modo Preciso** (**Não / Às vezes / Sim**) para reduzir empates entre os perfis.

---

## Funcionalidades

* **Escolha de modo:**
  * **Modo Clássico:** Sim (1 ponto) / Não (0 pontos) — máximo de 10 pontos por perfil.
  * **Modo Preciso:** Sim (2 pontos) / Às vezes (1 ponto) / Não (0 pontos) — máximo de 20 pontos por perfil.
* **Fluxo interativo:** Uma afirmação por vez, barra de progresso em tempo real, avanço automático e botão para voltar e revisar respostas anteriores.
* **Resultado completo:** Identificação automática de perfil predominante, misto ou equilibrado, com barras de pontuação bruta, percentual relativo e descrição das características.
* **Gabarito expansível:** Permite conferir todas as 30 afirmações respondidas e a qual canal cada uma pertence.
* **Compartilhamento rápido:** Botão para copiar o resumo do resultado para a área de transferência.
* **Design responsivo:** Adaptado para computador, tablet e celular.

---

## Tecnologias Utilizadas

* **HTML5**
* **Tailwind CSS** (via CDN)
* **JavaScript (Vanilla)** — sem dependências externas ou necessidade de build.

---

## Como Usar

Como o projeto funciona em um único arquivo HTML, não é necessário instalar nenhuma dependência:

1. Clone ou baixe este repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
   ```
2. Abra o arquivo `teste-perfil-vac.html` (ou `index.html`, caso renomeie) diretamente no seu navegador.

### Publicando no GitHub Pages (Opcional)
Se quiser disponibilizar o teste online gratuitamente pelo GitHub:
1. Renomeie o arquivo principal para `index.html`.
2. No repositório do GitHub, acesse **Settings** → **Pages**.
3. Em **Branch**, selecione `main` (pasta `/root`) e clique em **Save**.
4. Em poucos instantes, o link público do seu teste estará no ar.
