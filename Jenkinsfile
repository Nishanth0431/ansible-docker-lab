pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Nishanth0431/ansible-docker-lab.git'
            }
        }

        stage('Deploy with Ansible') {
            steps {
                sh '''
                ansible-playbook -i inventory docker_setup.yml -u nishanth
                '''
            }
        }
    }
}
