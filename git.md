# iniciar repositorio git
```
git init
incia o git
```

# configuraçoes iniciais
```
git config --global user.name "Nome"
git config --global user.email "Email"
define o nome e email de cada usuario
```

# adicionar mudanças no pacote
```
git add .
adiciona as mudanças localmente
```
# fechar o pacote e salvar no historico
```
git commit -m "Mensagem"
confirma a atualização 
```

# verificar status do repositorio
```
git status
mostra o status do repositorio
```

# mostrar historico de commits
```
git log
mostra todos registros feitos 
```

# vinculular repositorio online
```
git remote add origin <Link>
conectar a maquina na nuvem
```

# verificar vinculo repositorio online
```
git remote -v
verifica conexão
```

# atualizar vinculo com repositorio online
```
git remote set-url origin <Link>
atualiza o acesso local para ficar igual a nuvem
```

# subir atualizações 
```
git push
atualizar
```

# baixar atualizações
```
git pull
baixar dados
```

# subir atualizações online com branch nova
```
git push --set-upstream origin <nome da branch>
atualizar em uma branch nova
```

# clonar repositorio
```
git clone <link>
replica o repositorio na maquina local
```

# criar nova Branch
```
git branch <nome da branch>
nova branch
```

# listar Branches
```
git branch 
mostra todas branches criadas
```

# trocar branch
```
git checkout <nome da branch>
troca para outra branch
```

# junta branches
```
git merge branches <nome branch>
junta a branch selecionada na branch sendo utilizada
```
