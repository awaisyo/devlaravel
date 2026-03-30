pipeline {
    agent any

    environment {
        // The exact path you provided
        DEPLOY_PATH = "/var/www/devla"
        RELEASE_DIR = "${DEPLOY_PATH}/releases/${BUILD_NUMBER}"
        SHARED_PATH = "${DEPLOY_PATH}/shared"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    composer install --no-interaction --prefer-dist --optimize-autoloader
                    composer require laravel/boost --dev --no-interaction
                    # npm install && npm run build # Uncomment if using Vite
                '''
            }
        }

        stage('Prepare Release') {
            steps {
                sh '''
                    mkdir -p ${RELEASE_DIR}
                    cp -rp . ${RELEASE_DIR}
                '''
            }
        }

        stage('Link Shared & Boost') {
            steps {
                sh '''
                    # Link the persistent .env and storage folder
                    ln -nfs ${SHARED_PATH}/.env ${RELEASE_DIR}/.env
                    rm -rf ${RELEASE_DIR}/storage
                    ln -nfs ${SHARED_PATH}/storage ${RELEASE_DIR}/storage
                    
                    # Run Laravel tasks
                    cd ${RELEASE_DIR}
                    php artisan boost:install --no-interaction
                    php artisan migrate --force
                    php artisan config:cache
                '''
            }
        }

        stage('Switch Live (Symlink)') {
            steps {
                // Instantly points the live site to the new build
                sh "ln -nfs ${RELEASE_DIR} ${DEPLOY_PATH}/current"
            }
        }

        stage('Cleanup') {
            steps {
                // Keep the 5 most recent builds
                sh "ls -dt ${DEPLOY_PATH}/releases/* | tail -n +6 | xargs -r rm -rf"
            }
        }
    }

    post {
        success {
            echo "Successfully deployed to /var/www/devla/current"
        }
    }
}
