pipeline {
    agent any
    stages {
        stage('Sey Hello') {
            steps {
                echo " Начинаем сборку"
                sh 'echo "Привет из bash"'
            }
        }
    }
    post {
        always {
            echo "Done"
        }
    }
}