Esse documento contém procedimentos de versionamento frequentemente utilizados pelos desenvolvedores. Contudo não são exaustivos, eventualmente são necessários outros comandos git.

O processo de versionamento segue o modelo do Gitflow[[1](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)][[2](https://jeffkreeftmeijer.com/git-flow/)].

## Uso das branchs:

*  master: Apenas versões de produção;
*  develop: Histórico de todas mudanças. Tudo que é feito em outras branchs é mergeado nessa branch em algum momento;
*  feature/*: São usadas para implementar novas funcionalidades. São criadas a partir da branch develop. Elas só são mergeadas na branch develop quando suas funcionalidades estão prontas e fazem parte da próxima release planejada. Não faça o merge se não fizer parte da próxima release;
*  bugfix/*: São usadas para implementar correções de bugs, em especial na branch release;
*  hotfix/*: São usadas para corrigir bugs pontuais. São criadas a partir da branch master. Quando mergeadas com a branch master, geram uma nova versão minor de produção;

* release/*: São compostas por um conjunto de funcionalidades que poderão fazer parte da próxima versão major de produção. Essas branches, criadas a partir da develop, passam por uma validação intensa para correção de bugs. Quando se tornam estáveis, são mergeadas na branch develop e master, surgindo uma nova versão major de produção;


## 1) Configuração inicial do ambiente:
Cada desenvolvedor executa esse procedimento uma única vez, para cada repositório do git.

`sudo apt-get install git-flow`

`git clone ...`

`cd pasta_local_do_repositorio`

`git flow init`  e preencha com os seguintes valores


Branch name for production releases: **master**
Branch name for "next release" development: **develop**
Feature branch prefix: **feature/**
Bugfix branch prefix: **bugfix/**
Release branch prefix: **release/**
Hotfix branch prefix: **hotfix/**
Support branch prefix: **support/**
Version tag prefix:  

Para conferir se a configuração foi feita corretamente, use o seguinte comando:

`git flow config`


## 2) Desenvolvimento de uma feature:

`git checkout develop`

`git pull origin develop`

`git flow feature start id_da_tarefa` seja redmine ou jira

Incluir/Editar/Excluir arquivos/pastas do projeto

`git add ...`

`git commit -m "WorkItem id_da_tarefa - breve descrição da tarefa"`

`git checkout develop`

`git pull origin develop`

`git checkout feature/id_da_tarefa`

`git rebase origin/develop`

Se ocorrer conflito, veja seção 2.1) deste documento.

`git flow publish id_da_tarefa` (Comando opcional que faz um backup no repositório remoto. Se foi executado esse comando, você deve seguir o procedimento da seção 2.2)

Se o trabalho desta tarefa esta pronto e **faz parte da próxima release planejada**, integre na branch develop através dos seguintes comandos.
`git flow feature finish id_da_tarefa`

`git push origin develop`


### 2.1) Resolução de conflitos:
