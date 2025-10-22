pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching project files from workspace...'
                sh 'ls -l /home/Rano/my-project'
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                echo 'Running Ansible to deploy NGINX...'
                sh '''
                    cd /home/Rano/my-project
                    ansible-playbook -i inventory/hosts.ini playbooks/deploy_nginx.yml
                '''
            }
        }
    }

    post {
        success {
            echo '✅ Deployment successful — NGINX should be running!'
        }
        failure {
            echo '❌ Deployment failed. Check Ansible or SSH configuration.'
        }
    }
}

