## Context oppsett på Windows

Her skal vi sette opp config for å logge på et cluster som kjører på AWS. I denne delen gjør vi det på en windows maskin. Dette gjøres **etter** installasjon av minikube og kubectl.

**1. Åpne environment variables**

![env01](./context/win/env_01.PNG)

![env](./context/win/1_env_menu.PNG)

**2. Velg "New" i dialogen for "System Variables"**

![new](./context/win/2_system.PNG)

**3. Legg in variabelen slik**

*Det er viktig at config ligger **før** aws.yml!*

![variable](./context/win/3_kubeconfig-windows.PNG)

**4. Liste ut det du har tilgjengelig**

```
kubectl config get-contexts
```

![contexts](./context/win/4_contexts.PNG)


## Context opsett på Mac

Her skal vi sette opp config for å logge på et cluster som kjører på AWS. I denne delen gjør vi det på en windows maskin. På en mac/linux maskin kan du legge variablene i ~/.bash_profile eller ~/.zshrc dersom du bruker zsh.

**1. Editer profilen din**

Åpne ~/.bash_profile eller ~/.zshrc (Lage filen dersom den ikke finnes)
Legg inn som på bildet under:

![config](./context/mac/01_zsh_config.png)


**2. Source filen**

*Dersom du har en terminal åpen, skriver du*, dersom du ikke har en terminal åpen, hopp over dette steget.

```
source ~/.bash_profile
```

Eller, dersom du bruker zsh

```
source ~/.zshrc
```

**3. Liste ut contexts**

```
kubectl config get-contexts
```

![context](context/mac/02_contexts.png)