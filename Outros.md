
**Outros**



Iniciar o Hyper-v (para de funcionar o VMWare)
DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V <br>
bcdedit /set hypervisorlaunchtype auto <br>

Parar o Hyper-v (volta a funcionar o VMWare) <br>

DISM /Online /Disable-Feature /FeatureName:Microsoft-Hyper-V <br>
bcdedit /set hypervisorlaunchtype off <br>