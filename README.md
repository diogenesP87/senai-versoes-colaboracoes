# SENAI — Versões e Colaborações

Exercício de versionamento e colaboração com Git e GitHub: solução de
conflitos de merge trabalhando em equipe.

## Objetivo

Praticar o fluxo de colaboração em um repositório compartilhado:

1. Clonar o repositório
2. Criar uma branch para a sua alteração
3. Fazer commits pequenos e descritivos
4. Abrir um pull request
5. Resolver conflitos de merge quando duas pessoas alteram o mesmo trecho
6. Revisar e aprovar o pull request de um colega

## Comandos essenciais

```bash
git clone <url-do-repositorio>
git checkout -b minha-branch
git add .
git commit -m "descrição da alteração"
git push origin minha-branch
```

## Resolvendo conflitos

Quando o Git marca um conflito, o arquivo fica assim:

```text
<<<<<<< HEAD
versão da branch atual
=======
versão da outra branch
>>>>>>> outra-branch
```

Edite o arquivo deixando só o conteúdo final, remova os marcadores
(`<<<<<<<`, `=======`, `>>>>>>>`) e conclua:

```bash
git add arquivo-conflitante
git commit
```

## Boas práticas

- Uma branch por tarefa
- Commits pequenos, um assunto por commit
- Mensagens de commit claras, no imperativo ("adiciona", "corrige")
- Atualizar a branch com a `main` antes de abrir o pull request
- Nunca forçar push (`--force`) em branch compartilhada
