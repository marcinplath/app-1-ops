pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Rozpoczynam budowanie aplikacji...'
                sh 'echo "Kompilacja zakończona sukcesem"'
            }
        }
        stage('Test') {
            steps {
                echo 'Uruchamiam testy...'
                sh 'echo "Wszystkie testy przeszły pomyślnie"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Wdrażam aplikację...'
                sh 'echo "Wdrożenie zakończone!"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline zakończył się pełnym sukcesem!'
        }
        failure {
            echo 'Wystąpił błąd podczas wykonywania pipeline.'
        }
    }
}
