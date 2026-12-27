pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Syntax Check') {
            steps {
                sh 'ansible-playbook -i inventory/hosts.ini playbooks/update-servers.yml --syntax-check'
            }
        }

        stage('Ansible Lint') {
            steps {
                sh 'ansible-lint playbooks/update-servers.yml'
            }
        }
    }
}
