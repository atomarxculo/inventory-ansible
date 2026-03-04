# Reporte a partir del inventario de Ansible

Este proyecto genera un reporte HTML a partir del inventario de Ansible, mostrando información detallada de los servidores y los contenedores Docker presentes en cada uno.

## Uso

```bash
cp hosts-example hosts
ansible-playbook -i hosts main.yml
```

