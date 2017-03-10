# Introdução
É notável durante o uso do script que algumas mensagens estranhas aparecem no output, como: 
* <code>WARNING: apt does not have a stable CLI interface. Use with caution in scripts.</code>
* <code>Gtk-Message: GtkDialog mapped without a transient parent. This is discouraged.</code>

Como são recorrentes durante o desenvolvimento, irei explicar o porquê delas aparecerem durante a execução do script.

## Warning
Como é sabido por alguns, o script possui uma interface gráfica chamada Zenity, que cria janelas a partir de comandos em shell. Zenity é nativo e pode ser executado em **praticamente** qualquer distro sem problemas. 
> Lembrando que a disponibilidade do script no momento é apenas para distribuições baseadas em Debian, sendo assim, Fedora, Arch Linux e outras ainda não são suportadas.

Durante o uso, o APT não espera que seja reproduzido e interpretado por meio de uma interface gráfica, e assim recomenda que o desenvolvedor **e** o usuário o utilizem em scripts com precaução.

## Gtk-Message
O gtk simplesmente reclama que o recurso de interface gráfica não fora propriamente implementado. Para consertar isso **de verdade**, seria necessário alterar o código fonte do Zenity para apoiar a utilização do transistent parent, e isso inclui re-compilar o código, lançar PR no launchpad do Zenity e etc. Como é apenas um aviso, este não afeta em momento algum a usabilidade do script.

# Conclusão
Sempre que reparar estas mensagens no <code>log.txt</code> do Agilize it ou algo do tipo, **ignore**. Eu vou consertar em próximos commits ou simplesmente eles sumirão com o passar dos updates do próprio Zenity e do APT.