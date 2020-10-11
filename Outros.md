
**Outros**

Question
Votar como Útil
0
Votar
8 anos depoissssssss...  uso os seguintes comandos..

Iniciar o Hyper-v (para de funcionar o VMWare)
DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V
bcdedit /set hypervisorlaunchtype auto

Parar o Hyper-v (volta a funcionar o VMWare)

DISM /Online /Disable-Feature /FeatureName:Microsoft-Hyper-V
bcdedit /set hypervisorlaunchtype off