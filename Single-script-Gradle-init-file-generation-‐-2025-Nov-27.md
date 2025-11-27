The following script generates the same Gradle init script the Step does (at the time of writing, 2025 Nov 27).

To run this script, add a `Script` step to your workflow. For later debugging we also suggest to set its title, to something like: `Maven Central URL Override for Gradle Repositories`

Specify the following as the content of the Script step:

```shell
#!/bin/bash
set -ex

# Create the Gradle init.d directory if it doesn't exist
mkdir -p "$HOME/.gradle/init.d"

# Write the Maven Central URL override init script
cat > "$HOME/.gradle/init.d/maven-central-url-override.init.gradle.kts" << 'EOF'
// init.gradle.kts
apply<InternalRepositoryPlugin>()

class InternalRepositoryPlugin : Plugin<Gradle> {
    override fun apply(gradle: Gradle) {
        val canBeMirrored: Spec<MavenArtifactRepository> =
            Spec { r -> r.getName().equals(ArtifactRepositoryContainer.DEFAULT_MAVEN_CENTRAL_REPO_NAME)
                    || r.getName().equals("Gradle Central Plugin Repository") }

        val useMirror: Action<MavenArtifactRepository> = Action {
            val mirrorUrl: String = "https://maven-central.storage.googleapis.com/maven2/"
            setUrl(mirrorUrl)
        }
        val configureMirror: Action<RepositoryHandler> = Action {
            withType(MavenArtifactRepository::class.java)
                .matching(canBeMirrored)
                .configureEach(useMirror)
        }
        gradle.beforeSettings(Action {
            configureMirror.execute(getBuildscript().getRepositories())
            // Note: PluginManagement repositories are not configurable because google's mirror URL is not compatible with Gradle's plugin portal
            //configureMirror.execute(getPluginManagement().getRepositories())
        })
        // Remove the settingsEvaluated part if you are using Gradle <6.8
        gradle.settingsEvaluated(Action {
            configureMirror.execute(getDependencyResolutionManagement().getRepositories())
        })
        gradle.beforeProject(Action {
            configureMirror.execute(getBuildscript().getRepositories())
        })
        gradle.afterProject(Action {
            configureMirror.execute(getRepositories())
        })
    }
}
EOF

echo "Maven Central URL override init script created successfully at $HOME/.gradle/init.d/maven-central-url-override.init.gradle.kts"

```

