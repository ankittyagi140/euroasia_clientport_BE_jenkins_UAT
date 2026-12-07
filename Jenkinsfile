/**
 * Stage CI for EuroAsia One (client portal v2 BE).
 * Modelled on the Jenkinsfile of the deployed client-portal-be (euroasia-client-portal_BE).
 *
 * Script Path  : Jenkinsfile.stage
 * Credentials  : github-pat (checkout), ghcr-token (push to GHCR), the same IDs as the existing job.
 *
 * Builds ghcr.io/euroasiasci/client-portal-be (v2 code replaces the v1 app under the same name), then triggers
 * the platform deploy job with APPLICATION=client-portal-be, which runs compose/dev/client-portal-be.yml from
 * Euroasia_inspection_infrastructure on the shared dev VM:
 *   API    https://one.api.dev.euroasiasci.com  (host nginx -> 127.0.0.1:8002)
 *   FE     https://one.dev.euroasiasci.com
 *   secret /opt/apps/secrets/dev/client-portal-be.env (v2 variable names)
 * TODO before the first run: confirm REPO_URL and GIT_BRANCH.
 */

pipeline {

    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 45, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '30'))
        skipDefaultCheckout(true)
    }

    environment {
        APP_NAME        = "client-portal-be"
        REPO_URL        = "https://github.com/ankittyagi140/euroasia_clientportal_BE.git"
        GIT_BRANCH      = "dev"
        DOCKER_BUILDKIT = "1"
        DOCKERFILE      = "Dockerfile"
        REGISTRY        = "ghcr.io/euroasiasci"
        IMAGE           = "${REGISTRY}/${APP_NAME}"
        IMAGE_TAG       = "${BUILD_NUMBER}"
        ENV_TAG         = "dev"
        PLATFORM_JOB    = "EUROASIA_SCI_CLIENT_PORTAL/Euroasia_Inspection/Euroasia_inspection_Infra/Euroasia_inspection_Infra"
    }

    stages {

        stage('Checkout') {
            steps {
                git(
                    branch: GIT_BRANCH,
                    credentialsId: 'github-pat',
                    url: REPO_URL
                )
                script {
                    env.GIT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                }
            }
        }

        stage('Lint & Unit Test') {
            steps {
                sh '''
                set -eux
                CI_CONTAINER="client-portal-be-ci-${BUILD_NUMBER}"
                docker rm -f "${CI_CONTAINER}" >/dev/null 2>&1 || true
                cleanup() { docker rm -f "${CI_CONTAINER}" >/dev/null 2>&1 || true; }
                trap cleanup EXIT
                docker run -d --name "${CI_CONTAINER}" -w /workspace \
                    ghcr.io/astral-sh/uv:python3.13-bookworm-slim \
                    sleep infinity
                docker cp "$PWD/." "${CI_CONTAINER}:/workspace"
                docker exec "${CI_CONTAINER}" bash /workspace/scripts/ci-lint-test.sh
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                set -eux
                docker build \
                    --pull \
                    --build-arg BUILDKIT_INLINE_CACHE=1 \
                    --label org.opencontainers.image.version=${BUILD_NUMBER} \
                    --label org.opencontainers.image.revision=${GIT_SHA} \
                    --label org.opencontainers.image.source=${REPO_URL} \
                    --label org.opencontainers.image.title=${APP_NAME} \
                    -f ${DOCKERFILE} \
                    -t ${IMAGE}:${IMAGE_TAG} \
                    -t ${IMAGE}:${ENV_TAG} \
                    .
                '''
            }
        }

        stage('Login GHCR') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'ghcr-token',
                        usernameVariable: 'GHCR_USER',
                        passwordVariable: 'GHCR_TOKEN'
                    )
                ]) {
                    sh '''
                    echo "${GHCR_TOKEN}" | docker login ghcr.io --username "${GHCR_USER}" --password-stdin
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                set -eux
                docker push ${IMAGE}:${IMAGE_TAG}
                docker push ${IMAGE}:${ENV_TAG}
                '''
            }
        }

        stage('Trigger Platform Deployment') {
            steps {
                script {
                    echo "Triggering Platform Deployment (stage) for ${APP_NAME}..."
                    build(
                        job: PLATFORM_JOB,
                        wait: true,
                        propagate: true,
                        parameters: [
                            string(name: 'APPLICATION', value: APP_NAME),
                            string(name: 'IMAGE_TAG', value: IMAGE_TAG),
                            string(name: 'ENVIRONMENT', value: ENV_TAG)
                        ]
                    )
                }
            }
        }
    }

    post {
        success {
            echo "EuroAsia One BE CI successful (stage): ${IMAGE}:${IMAGE_TAG} from ${GIT_BRANCH}@${GIT_SHA}"
        }
        failure {
            echo "EuroAsia One BE CI failed (stage): build ${BUILD_NUMBER}"
        }
        always {
            sh 'docker logout ghcr.io || true'
            cleanWs()
        }
    }
}
