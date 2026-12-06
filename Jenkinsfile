
pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                    .venv/bin/pip install pytest
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '.venv/bin/python -m pytest -v'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-cicd-app:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f cicd-app || true

                    docker run -d --name cicd-app \
                        -p 5000:5000 \
                        jenkins-cicd-app:${BUILD_NUMBER}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    for i in $(seq 1 15); do
                        if curl -fsS http://localhost:5000/health; then
                            echo "Application is healthy!"
                            exit 0
                        fi

                        echo "Waiting for application to start..."
                        sleep 2
                    done

                    echo "Application failed to become healthy"
                    docker logs cicd-app
                    exit 1
                '''
            }
        }
    }
}

         
