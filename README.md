# DO407-DO409

## Objetivo

Exercícios práticos dos cursos Red Hat DO407 (Automation with Ansible) e DO409 (Automation with Ansible II: Ansible Tower), em um laboratório pessoal (`*.home.local`).

## Como funciona

- `auth.yml`: roda os 16 exercícios (`roles/exe1` a `roles/exe16`), cada um em seu respectivo host/grupo de laboratório.
- Cada role em `roles/exeN` corresponde a um exercício específico do curso (autorização de chave SSH, criação de usuário, sudoers, etc.).

## Uso

```bash
ansible-playbook auth.yml -e "username=usuario pw=senha"
```

## Segurança

- Nenhuma credencial real foi encontrada; os valores de usuário/senha são parametrizados via `{{ username }}`/`{{ pw }}`.
- `group_vars/all` contém apenas dados do laboratório pessoal (`centos05.home.local`); nenhum dado de empresa foi encontrado.
