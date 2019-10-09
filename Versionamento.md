Esse documento contém procedimentos de versionamento frequentemente utilizados pelos desenvolvedores. Contudo não são exaustivos, eventualmente são necessários outros comandos git.

O processo de versionamento segue o modelo do Gitflow[[1](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)][[2](https://jeffkreeftmeijer.com/git-flow/)].

## Uso das branchs:

*  master: Apenas versões de produção;
*  develop: Histórico de todas mudanças. Tudo que é feito em outras branchs é mergeado nessa branch em algum momento;
*  feature/*: São usadas para implementar novas funcionalidades. São criadas a partir da branch develop. Elas só são mergeadas na branch develop quando suas funcionalidades estão prontas e fazem parte da próxima release planejada. Não faça o merge se não fizer parte da próxima release;
*  bugfix/*: São usadas para implementar correções de bugs, em especial na branch release;
*  hotfix/*: São usadas para corrigir bugs pontuais. São criadas a partir da branch master. Quando mergeadas com a branch master, geram uma nova versão minor de produção;

* release/*: São compostas por um conjunto de funcionalidades que poderão fazer parte da próxima versão major de produção. Essas branches, criadas a partir da develop, passam por uma validação intensa para correção de bugs. Quando se tornam estáveis, são mergeadas na branch develop e master, surgindo uma nova versão major de produção;