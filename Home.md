Tarefas realizadas:
-Instalar Ansible.
-Instalar git.
-Clonar rep na VM.

Tarefas por realizar:
-deploy_ghost.yaml.
-undeploy_ghost.yaml.
-finalizar inventory/gcp.yaml.
--Pasta Roles:
A pasta roles que inclui os roles Ansible necessários para a execução dos 5 playbooks anteriores.
- Os roles gke_cluster_create e gke_cluster_destroy necessitam de uma conta de serviço e da
ferramenta Google Cloud CLI para aceder ao GKE (Nota: ver slides GKE no Blackboard).
-O role test_ghost, invocado pelo playbook test-all.yml, testa a disponibilidade da aplicação
Ghost, por exemplo, efetuando um pedido HTTP GET à página principal do Blog.
---x---
