* /
    * project/ (sbt plugins and build helper code)
        * build.properties (used to inform sbt which version it should use for the build)
    * src/
        * main/
            * scala/ (scala sources)
            * java/ (java sources)
            * resources/ (resources are all noncompiled files that should be on the classpath at runtime)
        * test/
            * scala/
            * java/
            * resources/
    * target/
    * build.sbt (defines the actual settings for the build)

