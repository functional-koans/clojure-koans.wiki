You can use [Eclipse](http://www.eclipse.org/ide/) with the [Counterclockwise](https://github.com/laurentpetit/ccw/wiki/GoogleCodeHome) plugin to work through the Clojure Koans.

To do so, we'll need to import the Clojure Koans project into Eclipse, but Eclipse cannot import "raw" Clojure projects. There are two ways of getting around this:

### Using `pom.xml`

* Run `lein pom`: this will generate a Maven `pom.xml` file
* In Eclipse, `Import` > `Existing Maven Project` and you're all set!

### Using [`lein-eclipse`](https://clojars.org/no-man-is-an-island/lein-eclipse)
* Add `[no-man-is-an-island/lein-eclipse "2.0.0"]` as a Leiningen plugin, either in Clojure-koans' `project.clj` or in a global `~/.lein/profiles.clj` so that it is available for all Leiningen projects
* Run `lein deps` and `lein eclipse`: this will create a `.project` and a `.classpath` file
* In Eclipse, `Import` > `Existing Project` and you're all set!



Resources:
* https://clojars.org/no-man-is-an-island/lein-eclipse
* http://tux2323.blogspot.co.nz/2010/08/import-clojure-leiningen-project-into.html
* https://github.com/functional-koans/clojure-koans/pull/87