pipeline {
    agent any

    stages {

        stage('Hello') {
            steps {
                sh 'echo Hello Nishanth'
            }
        }

        stage('System Info') {
            steps {
                sh 'hostname'
                sh 'whoami'
                sh 'date'
            }
        }
    }
}
