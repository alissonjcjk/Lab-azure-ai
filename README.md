# Explorando IA na Azure: Speech & Language Studio

Meu nome é **Alisson da Silva Bernadino**, sou estudante de Ciência da Computação e criei esse repositório para guardar minhas anotações e mostrar um pouco do que aprendi no desafio da DIO sobre **Azure Speech Studio** e **Language Studio**.

Confesso que no começo achei que ia ser complicado, cheio de linha de código complexa e configuração chata. Mas mexer na plataforma em nuvem da Microsoft tem sido uma experiência bem legal e até mais simples do que desenvolver certas coisas do zero. Vou resumir aqui como foi a minha prática e os meus aprendizados.

---

## Brincando com o Azure Speech Studio

A primeira parte do laboratório que eu testei foi o foco em voz. A ideia era ver como a Inteligência Artificial consegue escutar o que a gente fala e transformar em texto, e também fazer o contrário.

O que eu testei por lá:
- **Fala para Texto (Speech-to-Text):** Tentei falar algumas frases e a IA transcreveu certinho. Achei muito maneiro como ela consegue pegar até as pausas, se a gente falar com calma. Imaginei logo vários usos pro mundo real, tipo aplicativos de acessibilidade ou criar um sistema rápido pra transcrever o que o professor fala nas aulas da faculdade (ia me salvar naquelas aulas infinitas).
- **Texto para Fala (Text-to-Speech):** Escrevi uns textos e escolhi uma voz. O legal é que não parece mais aqueles robôs duros de antigamente, é bem natural. 

**Insight do Alisson:** Para quem ainda não tem tanta experiência ou uma bagagem matemática pesada pra criar modelos de IA do zero (como eu), usar essa ferramenta pronta salva muito a vida. A gente só manda os dados pra API e a mágica acontece.

---

## Analisando Textos com o Azure Language Studio

Depois da voz, pulei para o Language Studio. Aqui a ideia é entender o *significado* de palavras soltas ou textos maiores.

O que eu achei mais interessante:
- **Análise de Sentimento:** Você joga uma frase e ela te diz se o nível do comentário é positivo, negativo ou neutro. Ficou claro pra mim que seria excelente pra colocar num site de e-commerce e analisar de modo automático se os clientes estão elogiando ou xingando muito um produto novo.
- **Extração de Entidades:** O modelo consegue "recortar" do texto informações chave, como nomes de pessoas famosas, lugares e datas. 

**Insight do Alisson:** Na faculdade a gente estuda uns conceitos de processamento de linguagem que dão um trabalhão gigante. Ver isso estruturado lá no portal da Azure, funcionando rápido, me fez perceber do porquê o mercado exige tanto computação em nuvem hoje em dia. É poder de processamento absurdo na ponta dos dedos.

---

## 📸 Prints da Prática no Azure

Aqui estão algumas capturas de tela mostrando os recursos em funcionamento lá no portal do Azure durante a realização deste laboratório:

![Demonstração 1](images/Screenshot_521.png)
![Demonstração 2](images/Screenshot_522.png)
![Demonstração 3](images/Screenshot_523.png)
![Demonstração 4](images/Screenshot_524.png)

---

## Como usar esse repositório

Se você também tá precisando de um material extra pra estudar, fica à vontade!

1. Na pasta `/images` do repositório você pode colocar (e visualizar) os prints da sua própria tela no momento em que tiver configurando e testando os recursos também!
2. Esses foram os links oficiais da documentação que mais me ajudaram a não ficar perdido:
   - [Laboratório do Speech Studio](https://microsoftlearning.github.io/AI-900-AIFundamentals.pt-br/Instructions/02b-create-speech.html)
   - [Laboratório do Language Studio](https://microsoftlearning.github.io/AI-900-AIFundamentals.pt-br/Instructions/02a-create-language.html)
   - Materiais de Git e GitHub da plataforma DIO.

---

## Conclusão

Esse desafio abriu muito a minha cabeça. Antes eu eu via as exigências, em várias oportunidades, de conhecimento na plataforma azure, mas estava postergando por achar que deveria dedicar muito tempo para aprender, pois seria algo muito difícil, mas não é. Usando os serviços cognitivos já pré-treinados, um dev júnior/estudante consegue pegar recursos poderosos para embarcar em aplicativos.

Ainda tenho muito o que estudar pro meu curso de Computação, lógico, mas já termino o desafio animado para tentar plugar algum recurso desses no meu próximo trabalho de faculdade.

---
_Feito com muita dedicação por Alisson da Silva Bernadino._
