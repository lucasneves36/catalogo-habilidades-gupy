# Catálogo de habilidades da Gupy

As **5.169 habilidades** que a Gupy aceita no campo "Habilidades" do currículo, extraídas do próprio autocomplete da plataforma.

O campo não é texto livre: ele busca numa lista fechada. Se o nome que você digita não é o nome que está lá, não é a mesma habilidade. Este repositório tem a lista inteira, o método de extração e um prompt para cruzar seu currículo com ela.

## ⬇️ Baixar

**[Baixar a lista (habilidades-gupy.txt)](https://github.com/lucasneves36/catalogo-habilidades-gupy/releases/latest/download/habilidades-gupy.txt)** — 5.169 linhas, 110 KB, um nome por linha.

Se preferir ver antes de baixar: [abrir o arquivo no navegador](https://github.com/lucasneves36/catalogo-habilidades-gupy/blob/main/habilidades-gupy.txt).

---

## O arquivo

| | |
|---|---|
| `habilidades-gupy.txt` | 5.169 nomes, um por linha, ordem alfabética |
| Fonte | `private-api.gupy.io/curriculums/skills/external-skills` |
| Extraído em | 16/12/2026 |
| Tamanho | 110 KB |

O catálogo é servido em vários idiomas (`locale=pt`, `en`, `es`) com o **mesmo número de entradas** — é um conjunto único de conceitos traduzido, não uma lista por idioma.

---

## Como foi extraído

### 1. Encontrar a chamada

O campo de habilidades tem `id="skills-search-autocomplete"`. Para descobrir o que ele consulta, basta trocar o `fetch` da página por uma versão que anota a URL e repassa a chamada:

```js
window.__log = [];
const of = window.fetch;
window.fetch = function (...a) {
  window.__log.push(typeof a[0] === 'string' ? a[0] : a[0]?.url);
  return of.apply(this, a);
};
```

Digitando qualquer coisa no campo, o log mostra:

```
https://private-api.gupy.io/curriculums/skills/external-skills?term=qual&locale=pt
https://private-api.gupy.io/curriculums/skills/external-skills?term=qual&locale=pt&searchMode=synonyms-autocomplete
```

### 2. Descobrir que o termo pode ser vazio

Chamando o mesmo endereço com `term=` vazio, a API não dá erro — ela devolve a coleção paginada:

```json
{ "results": [ { "id": "...", "name": "Pacote Office" } ], "nextPageToken": "eyJwYWdlIjoyLCJwZXJQYWdlIjoxMH0=" }
```

### 3. Abrir o token de paginação

O `nextPageToken` parece um cursor opaco. Não é:

```js
atob("eyJwYWdlIjoyLCJwZXJQYWdlIjoxMH0=")
// {"page":2,"perPage":10}
```

É JSON em base64. Então dá para fabricar o token com o tamanho de página que se quiser — e o servidor aceita. Sem isso seriam 517 requisições de 10 em 10. Com `perPage: 1000`, são 6.

### 4. Varrer até acabar

```js
const base = "https://private-api.gupy.io/curriculums/skills/external-skills";
const tk = (page, perPage) => btoa(JSON.stringify({ page, perPage }));

const todas = [];
for (let p = 1; p <= 8; p++) {
  const url = base + "?term=&locale=pt&pageToken=" + encodeURIComponent(tk(p, 1000));
  const j = await fetch(url, { credentials: 'include' }).then(r => r.json());
  if (!j.results?.length) break;
  todas.push(...j.results.map(x => x.name));
}

const unicas = [...new Set(todas)].sort((a, b) => a.localeCompare(b, 'pt'));
console.log(todas.length, unicas.length); // 5171 5169
```

Páginas 1 a 5 trazem 1.000 cada, a 6 traz 171, a 7 vem vazia.

### 5. Salvar

```js
const a = document.createElement("a");
a.href = URL.createObjectURL(new Blob([unicas.join("\n")], { type: "text/plain;charset=utf-8" }));
a.download = "habilidades-gupy.txt";
a.click();
```

---

## Como usar

O campo aceita **até 30 habilidades** — o contador da própria página marca "30 de 30" quando cheio. Escolher quais é o problema real.

Suba no Claude ou no ChatGPT o seu currículo exportado da Gupy (**Minha conta → Baixar dados da sua conta**) junto com `habilidades-gupy.txt`, e cole o prompt abaixo.

```
Você vai me ajudar a preparar meu perfil na plataforma Gupy.

Estou enviando dois arquivos:
1. Meu currículo, exportado da própria Gupy
2. "habilidades-gupy.txt" — o catálogo oficial de habilidades da Gupy,
   5.169 entradas, uma por linha

REGRA INEGOCIÁVEL
Não invente nada. Use apenas experiências, ferramentas, sistemas, normas
e resultados que estão escritos no meu currículo. Se um termo do catálogo
descreve algo parecido mas não idêntico ao que eu fiz, não use. Em dúvida,
pergunte antes de assumir. É melhor entregar menos e correto.

------------------------------------------------------------------
ENTREGA 1 — O que já existe no meu currículo

Leia a seção "Experiência profissional" e liste os termos técnicos,
ferramentas, sistemas, normas e metodologias que aparecem.
Para cada um, diga em qual experiência ele aparece.

------------------------------------------------------------------
ENTREGA 2 — As habilidades para o campo Habilidades da Gupy

Para cada termo da Entrega 1, encontre o correspondente no catálogo.
Use o nome EXATAMENTE como está escrito no arquivo, com prefixos,
siglas e parênteses — o campo da Gupy só aceita os nomes do catálogo.

Monte esta tabela:

| Termo no meu currículo | Nome exato no catálogo |

Não ordene por importância e não escolha por mim: você não tem como
saber o que a minha vaga-alvo pede. Me entregue a tabela completa
para eu escolher.

Em seguida, liste à parte os termos que eu faço e que NÃO existem no
catálogo. Não force correspondência para eles.

------------------------------------------------------------------
ENTREGA 3 — As descrições das experiências

Reescreva a descrição de cada experiência profissional usando a
terminologia do catálogo SOMENTE onde ela descreve corretamente o que
eu fiz.

Três regras para esta entrega:
- Mantenha prosa natural. Não transforme a descrição em lista de
  palavras-chave: quem lê depois da ordenação é uma pessoa.
- Não acrescente nenhuma atividade, ferramenta ou resultado que não
  esteja no texto original.
- Onde houver um número no meu currículo, preserve. Onde não houver,
  não invente — marque [NÚMERO?] para eu preencher.
```

### Versão com os anúncios da sua vaga

Sem os anúncios da vaga que você quer, nenhuma IA sabe o que aquela vaga pede — qualquer ordenação por "relevância" é chute. Para o método completo, junte de 10 a 15 descrições de vagas reais do seu cargo-alvo num `anuncios.txt` e acrescente antes da Entrega 1:

```
ENTREGA 0 — O que o cargo-alvo pede
Leia os anúncios e extraia os termos técnicos, ferramentas, normas e
responsabilidades que aparecem. Conte em quantos anúncios cada termo
aparece e me entregue em ordem decrescente de frequência.

Depois compare com o meu currículo e liste os termos frequentes nos
anúncios que NÃO têm respaldo na minha experiência. Não tente
encaixá-los: só me diga quais são e em quantos anúncios aparecem.
```

---

## Por que isso importa

Segundo a documentação da Gupy, a ordenação lê dois campos do seu perfil:

> "A ordenação é uma leitura técnica das informações disponibilizadas no seu perfil, nos campos Experiência e Habilidades."

E sobre como ela lê:

> "Diferente de sistemas antigos de filtragem, que buscavam palavras-chave de maneira rígida, a tecnologia da Gupy entende contexto"

Ou seja: **empilhar palavra-chave não funciona.** O catálogo serve para você usar o vocabulário que a plataforma reconhece — no campo Habilidades, onde o nome exato é obrigatório, e na descrição da experiência, dentro de frases que uma pessoa consiga ler.

A ordenação também **não elimina ninguém**. Quem reprova são os requisitos obrigatórios e as perguntas eliminatórias da vaga. Estar bem posicionado não contrata: faz você ser lido primeiro.

Fontes:

- [Como funciona a ordenação da Gupy](https://www.gupy.io/blog-do-emprego/como-funciona-a-ordenacao-da-gupy)
- [Ordenação de pessoas candidatas: guia completo](https://www.gupy.io/blog-do-emprego/algoritmo-de-pessoas-candidatas)

---

## Limitações e o que não foi verificado

- **A extração usou uma sessão logada** (`credentials: 'include'`). Não testei se o endpoint responde sem login.
- **Não testei se o campo aceita texto livre** fora do catálogo. A afirmação de que ele é fechado vem do comportamento do autocomplete, não de uma recusa observada.
- **O parâmetro `searchMode=synonyms-autocomplete` não foi decifrado.** Chamado isoladamente, retorna vazio. O nome sugere uma tabela de sinônimos, mas isso é leitura do nome do parâmetro, não evidência.
- **A busca do campo devolve no máximo 10 resultados por consulta.** É por isso que o catálogo parece menor do que é.
- **Esta é uma foto de 16/12/2026.** A Gupy pode adicionar ou remover entradas a qualquer momento.

---

## Aviso

Não tenho vínculo com a Gupy. Os dados aqui vêm de um endpoint público do autocomplete da própria plataforma — o mesmo que o navegador de qualquer candidato chama a cada letra digitada no campo. Nenhum dado de candidato foi coletado: a lista contém apenas nomes de habilidades.

Isso não garante aprovação em processo seletivo nenhum. Aumenta a chance de o seu perfil ser lido por quem decide.
