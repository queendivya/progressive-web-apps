pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Repository') {
            steps {
                sh '''
                    git --version
                    git log -1 --oneline
                    test -f Jenkinsfile
                '''
            }
        }
    }

    post {
        success {
            echo 'GitHub checkout and repository verification passed.'
        }

        failure {
            echo 'Build failed. Review Console Output.'
        }
    }
}
