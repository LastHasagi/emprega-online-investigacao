# Emprega Online: de onde vêm as vagas

Em 26/12/2026 eu busquei vaga de Domador de Dragões em Curitiba no site empregaonline.com. O site achou 71.

Este repositório guarda o que o site entregava ao navegador naquele dia, para quem quiser conferir por conta própria.

## O que eu encontrei

1. A lista de vagas que o próprio site publica, em `empregaonline.com/api/jobs`, respondeu `{"jobs":[],"total":0,"page":1,"totalPages":1}` às 09:59 e às 10:32.
2. Quando você clica em Buscar, o navegador não faz nenhuma requisição ao servidor. A barra "Cobrindo vagas em todo o país..." espera 6 segundos dentro do próprio navegador.
3. As vagas são montadas no navegador. O código pega a empresa numa lista fixa de 560 nomes e sorteia salário, telefone e e-mail do recrutador. Se o cargo digitado não está no dicionário dele, a vaga sai com o texto que você digitou.
4. A mesma busca, feita quatro vezes no mesmo dia, deu 104, 94, 98 e 71 vagas.
5. O endereço `empregaonline.com/vaga/` aceita qualquer código depois da barra. Eu inventei `bytesoul26` e o site mostrou uma vaga de Técnico em Telecomunicações na Construtora Tenda, em Vitória, com "+75 candidatos" às 10:35 e "+21" às 10:49.
6. Algumas vagas aparecem bloqueadas, com o aviso "Nossa Inteligência Artificial (IA) classificou esta oportunidade como VIP". O contato do recrutador aparece mascarado, ao lado do botão do plano VIP: R$ 19,90 por mês ou R$ 29,90 por ano.

Os termos de uso dizem que o site é um "portal digital voltado à divulgação informativa" e que não garante contratação. Não achei neles aviso de que as vagas são geradas. Também não achei CNPJ nem razão social no site.

## O que eu não testei

Não criei conta e não paguei o plano VIP. Não sei o que ele entrega.

## Como conferir sem ser de tecnologia

Digite `empregaonline.com/vaga/` no navegador e escreva qualquer coisa depois da barra.

## Como conferir sendo de tecnologia

Abra o site, aperte F12, vá na aba Rede e busque um cargo que não existe. Preencha cidade, cargo e salário, porque o formulário exige os três.

## Onde olhar no código

Os arquivos estão em `site/assets/`, minificados, do jeito que o site entrega. Procure por estes trechos literais:

| Trecho | Arquivo | O que é |
|---|---|---|
| `contact_email:"rh@"` | `JobCard-Gml92MKK.js` | e-mail do recrutador: "rh@" mais o nome da empresa mais ".com" |
| `contact_phone:"("` | `JobCard-Gml92MKK.js` | telefone: DDD sorteado entre 11 e 90, um 9 e oito dígitos sorteados |
| `totalJobs:1247,totalCompanies:340` | `JobCard-Gml92MKK.js` | contador de vagas e empresas, que soma de 2 a 6 a cada busca |
| `isDynamic` | `JobCard-Gml92MKK.js` | cargo fora do dicionário vira vaga com o texto digitado |
| `classificou esta oportunidade como` | `JobCard-Gml92MKK.js` | aviso da vaga VIP |
| `const c=6e3` | `Home-VbDgUMqZ.js` | os 6 segundos da barra de busca |
| `Erro ao regenerar vaga do ID` | `JobPage-Ca-_N7ia.js` | a página da vaga reconstrói a vaga a partir do código do endereço |

## O que tem aqui

- `site/`: a página inicial e os arquivos de código e estilo que o site servia em 26/12/2026.
- `api/`: as duas respostas de `empregaonline.com/api/jobs`.
- `paginas/`: o texto dos termos de uso, da política de privacidade e da página de planos.
- `prints/`: telas do site com título e moldura meus. A tela do site não foi alterada.
- `WAYBACK.md`: o link da cópia de cada arquivo no Wayback Machine, com o SHA-256 do arquivo daqui. A cópia de lá tem data de um terceiro, então dá para comparar as duas.
- `SHA256SUMS.txt`: a soma de todos os arquivos deste repositório.

## Sobre esta cópia

O código em `site/` pertence a quem fez o Emprega Online. Ele está aqui sem alteração, para crítica e pesquisa, porque é o que o site envia para o navegador de qualquer visitante.

Se você é do Emprega Online e quer explicar de onde vêm as vagas, abra uma issue.
