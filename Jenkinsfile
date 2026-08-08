pipeline {
    agent any

    tools {
        nodejs 'nodejs-20'
    }

    options {
        disableConcurrentBuilds()
        timestamps()
        skipDefaultCheckout(true)
        buildDiscarder(logRotator(
            numToKeepStr: '10',
            artifactNumToKeepStr: '5'
        ))
    }

    parameters {
        booleanParam(
            name: 'FIRST_RUN',
            defaultValue: false,
            description: 'Configure Nginx domain and HTTPS'
        )

        string(
            name: 'DOMAIN',
            defaultValue: '',
            description: 'Application domain, for example: react.example.com'
        )

        string(
            name: 'SSL_EMAIL',
            defaultValue: '',
            description: 'Email address used by Certbot'
        )
    }

    environment {
        REPOSITORY_URL = 'https://github.com/theanglay/reactjs-devop8-template.git'
        REPOSITORY_BRANCH = 'main'

        IMAGE_NAME = 'theanglay/reactjs-devop'
        IMAGE_TAG = "${BUILD_NUMBER}"

        CONTAINER_NAME = 'reactjs-container'
        HOST_PORT      = '3006'
        CONTAINER_PORT = '3000'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning GitHub repository...'

                git branch: "${REPOSITORY_BRANCH}",
                    url: "${REPOSITORY_URL}"

                sh '''
                    echo "Commit: $(git rev-parse --short HEAD)"
                    echo "Branch: ${REPOSITORY_BRANCH}"
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Node.js dependencies...'

                sh '''
                    node --version
                    npm --version

                    if [ -f package-lock.json ]; then
                        npm ci
                    else
                        npm install
                    fi
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running React tests...'

                sh '''
                    CI=true npm test -- --watchAll=false
                '''
            }
        }

        stage('Build React Application') {
            steps {
                echo 'Building React application...'

                sh '''
                    npm run build
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building ${IMAGE_NAME}:${IMAGE_TAG}..."

                sh '''
                    docker build \
                        --tag "${IMAGE_NAME}:${IMAGE_TAG}" \
                        --tag "${IMAGE_NAME}:latest" \
                        .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'CREDENTIAL_HW',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
        
                        DOCKER_USER_CLEAN="$(printf '%s' "$DOCKERHUB_USER" | tr -d '[:space:]')"
                        DOCKER_TOKEN_CLEAN="$(printf '%s' "$DOCKERHUB_TOKEN" | tr -d '[:space:]')"
        
                        if [ "$DOCKER_USER_CLEAN" != "theanglay" ]; then
                            echo "Incorrect Docker Hub username in Jenkins."
                            echo "Expected username: theanglay"
                            exit 1
                        fi
        
                        if [ -z "$DOCKER_TOKEN_CLEAN" ]; then
                            echo "Docker Hub token is empty."
                            exit 1
                        fi
        
                        TEMP_DOCKER_CONFIG="$(mktemp -d)"
                        export DOCKER_CONFIG="$TEMP_DOCKER_CONFIG"
                        trap 'rm -rf "$TEMP_DOCKER_CONFIG"' EXIT
        
                        printf '%s' "$DOCKER_TOKEN_CLEAN" |
                            docker login \
                                --username "$DOCKER_USER_CLEAN" \
                                --password-stdin
        
                        docker push "${IMAGE_NAME}:${IMAGE_TAG}"
                        docker push "${IMAGE_NAME}:latest"
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm --force "${CONTAINER_NAME}" >/dev/null 2>&1 || true
        
                    docker run \
                        --detach \
                        --restart unless-stopped \
                        --name "${CONTAINER_NAME}" \
                        --publish "${HOST_PORT}:${CONTAINER_PORT}" \
                        "${IMAGE_NAME}:${IMAGE_TAG}"
        
                    docker port "${CONTAINER_NAME}"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    attempt=1
                    max_attempts=12
        
                    while [ "$attempt" -le "$max_attempts" ]; do
                        if curl \
                            --fail \
                            --silent \
                            --show-error \
                            --max-time 5 \
                            "http://127.0.0.1:${HOST_PORT}" \
                            >/dev/null; then
        
                            echo "Deployment verified successfully."
                            echo "Application: http://SERVER_IP:${HOST_PORT}"
                            exit 0
                        fi
        
                        echo "Waiting for application: attempt ${attempt}/${max_attempts}"
        
                        docker ps --all \
                            --filter "name=${CONTAINER_NAME}" \
                            --format 'Container: {{.Names}} | Status: {{.Status}} | Ports: {{.Ports}}'
        
                        sleep 5
                        attempt=$((attempt + 1))
                    done
        
                    echo "Application health check failed."
                    docker logs --tail 100 "${CONTAINER_NAME}" || true
                    exit 1
                '''
            }
        }

        stage('Configure Domain and HTTPS') {
            when {
                expression {
                    return params.FIRST_RUN
                }
            }

            steps {
                echo 'Configuring Nginx and HTTPS...'

                sh '''
                    if [ -z "${DOMAIN}" ]; then
                        echo "DOMAIN is required when FIRST_RUN is enabled."
                        exit 1
                    fi

                    if [ -z "${SSL_EMAIL}" ]; then
                        echo "SSL_EMAIL is required when FIRST_RUN is enabled."
                        exit 1
                    fi

                    if ! command -v nginx >/dev/null 2>&1; then
                        echo "Nginx is not installed on this server."
                        exit 1
                    fi

                    if ! command -v certbot >/dev/null 2>&1; then
                        echo "Certbot is not installed on this server."
                        exit 1
                    fi

                    NGINX_CONFIG="/etc/nginx/sites-available/${DOMAIN}"

                    sudo tee "${NGINX_CONFIG}" >/dev/null <<NGINX_EOF
                    server {
                        listen 80;
                        listen [::]:80;

                        server_name ${DOMAIN};

                        location / {
                            proxy_pass http://127.0.0.1:${HOST_PORT};
                            proxy_http_version 1.1;

                            proxy_set_header Host \\$host;
                            proxy_set_header X-Real-IP \\$remote_addr;
                            proxy_set_header X-Forwarded-For \\$proxy_add_x_forwarded_for;
                            proxy_set_header X-Forwarded-Proto \\$scheme;

                            proxy_set_header Upgrade \\$http_upgrade;
                            proxy_set_header Connection "upgrade";
                        }
                    }
                    NGINX_EOF

                    sudo ln -sfn \
                        "${NGINX_CONFIG}" \
                        "/etc/nginx/sites-enabled/${DOMAIN}"

                    sudo nginx -t
                    sudo systemctl reload nginx

                    sudo certbot \
                        --nginx \
                        --domain "${DOMAIN}" \
                        --email "${SSL_EMAIL}" \
                        --agree-tos \
                        --non-interactive \
                        --redirect

                    echo "HTTPS configured successfully: https://${DOMAIN}"
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully."
            echo "Docker image: ${IMAGE_NAME}:${IMAGE_TAG}"
            echo "Application URL: http://SERVER_IP:${HOST_PORT}"

            script {
                if (params.FIRST_RUN && params.DOMAIN?.trim()) {
                    echo "HTTPS URL: https://${params.DOMAIN.trim()}"
                }
            }
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'

            sh '''
                docker ps --all \
                    --filter "name=${CONTAINER_NAME}" || true

                docker logs \
                    --tail 100 \
                    "${CONTAINER_NAME}" || true
            '''
        }

        always {
            echo 'Cleaning up credentials and workspace...'

            sh '''
                docker logout docker.io >/dev/null 2>&1 || true
            '''

            deleteDir()
        }
    }
}