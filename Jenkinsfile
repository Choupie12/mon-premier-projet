
pipeline {

    agent {
        label 'docker-agent'
    }

    parameters {
        choice(
            name: 'APP_ENV',
            choices: ['development', 'testing', 'production'],
            description: 'Environnement cible'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Executer les tests ?'
        )

        string(
            name: 'APP_VERSION',
            defaultValue: '1.0.0',
            description: 'Version de l application'
        )
    }

    environment {
        APP_NAME = 'mon-application'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Recuperation du code source'
                echo "Application : ${env.APP_NAME}"
                echo "Environnement : ${params.APP_ENV}"
                echo "Version : ${params.APP_VERSION}"
            }
        }

        stage('Build') {
            steps {
                echo 'Construction de l application'
                sh '''
                    mkdir -p build
                    echo "Application : $APP_NAME" > build/application.txt
                    echo "Environnement : $APP_ENV" >> build/application.txt
                    echo "Version : $APP_VERSION" >> build/application.txt
                    cat build/application.txt
                '''
            }
        }

        
stage('Test') {
    when {
        expression {
            params.RUN_TESTS == true
        }
    }

    steps {
        catchError(
            buildResult: 'UNSTABLE',
            stageResult: 'FAILURE',
            message: 'Les tests ont echoue'
        ) {
            sh '''
                echo "Simulation d'un echec des tests..."
                exit 1
            '''
        }

        echo 'Le Pipeline continue apres la gestion de l erreur.'
    }
}


        stage('Deploy') {
            steps {
                echo "Deploiement vers ${params.APP_ENV}"
                sh '''
                    mkdir -p deployment
                    cp build/application.txt deployment/
                    echo "Deploiement termine."
                    cat deployment/application.txt
                '''
            }
        }
    }

    post {

        always {
            echo 'Le pipeline est termine.'
        }

        success {
            echo 'SUCCESS : le pipeline a ete execute avec succes.'
        }

        failure {
            echo 'FAILURE : une erreur est survenue.'
        }

        cleanup {
            echo 'Fin du traitement Jenkins.'
        }
        unstable {
            echo 'UNSTABLE : le pipeline contient une erreur non bloquante.'
        }
    }
}


