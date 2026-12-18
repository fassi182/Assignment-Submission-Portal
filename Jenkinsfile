
pipeline {
    agent {
        label '42-linux'
    }

    options {
    disableConcurrentBuilds()
}

    environment {
        REPORT_FILE = 'test-report.json'
        JUNIT_FILE = 'pytest-results.xml'
        PYTEST_EXIT_CODE = '0'
        PIP_CACHE_DIR = '/home/jenkins/agent/.cache/pip'
    }

    stages {

        stage('Checkout') {
            steps {
                script {
                    def scmInfo = checkout scm

                    env.COMMIT_SHA = scmInfo.GIT_COMMIT ?: sh(
                        script: 'git rev-parse HEAD',
                        returnStdout: true
                    ).trim()

                    env.BRANCH = (scmInfo.GIT_BRANCH ?: 'unknown')
                        .replaceFirst(/^origin\//, '')

                    def remoteUrl = sh(
                        script: 'git config --get remote.origin.url',
                        returnStdout: true
                    ).trim()

                    env.REPO_NAME = remoteUrl.tokenize('/').last()
                        .replaceFirst(/\.git$/, '')

                    echo "Repository: ${env.REPO_NAME}"
                    echo "Branch: ${env.BRANCH}"
                    echo "Commit: ${env.COMMIT_SHA}"
                }
            }
        }

        stage('Environment Check') {
            steps {
                echo "Job Name: ${env.JOB_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Agent Name: ${env.NODE_NAME}"

                sh '''
                    python3 --version
                    pip3 --version
                    git --version
                    pwd
                '''
            }
        }

        stage('Install Dependencies') {
    steps {
        sh '''
            python3 -m venv .venv

            .venv/bin/python -m pip install \
                --disable-pip-version-check \
                --cache-dir "$PIP_CACHE_DIR" \
                --retries 5 \
                --timeout 120 \
                -r requirements.txt
        '''
    }
}

        stage('Test') {
            steps {
                script {
                    int result = sh(
                        script: '''
                            .venv/bin/python -m pytest tests/ \
                                -v \
                                --json-report \
                                --json-report-file=test-report.json \
                                --junitxml=pytest-results.xml
                        ''',
                        returnStatus: true
                    )

                    env.PYTEST_EXIT_CODE = result.toString()

                    if (result != 0) {
                        currentBuild.result = 'FAILURE'
                        echo "Tests failed with exit code: ${result}"
                        echo "Pipeline will continue to generate and send the report."
                    } else {
                        echo "All tests passed."
                    }
                }
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    test -f test-report.json
                    echo "Actual pytest JSON report generated:"
                    cat test-report.json
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts(
                    artifacts: 'test-report.json,pytest-results.xml',
                    fingerprint: true
                )
            }
        }

        stage('Send Report') {
            steps {
                sh '''
                    .venv/bin/python - <<'PY'
import json
import os
import requests

with open("test-report.json", "r", encoding="utf-8") as file:
    pytest_report = json.load(file)

payload = {
    "repo_name": os.environ["REPO_NAME"],
    "branch": os.environ["BRANCH"],
    "commit_sha": os.environ["COMMIT_SHA"],
    "run_id": os.environ["BUILD_NUMBER"],
    "pytest_report": pytest_report
}

url = "http://host.docker.internal:5001/report"

response = requests.post(url, json=payload, timeout=30)

print("Receiver response:", response.status_code)
print(response.text)

response.raise_for_status()
print("Report successfully delivered to local receiver.")
PY
                '''
            }
        }
    }

    post {
        always {
            echo "Pipeline completed. Final status: ${currentBuild.currentResult}"
        }
    }
}
