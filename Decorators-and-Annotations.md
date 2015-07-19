It is super important to know what a decorator is, what annotations are, and how they are used. Here is a [really good article on the subject](http://blog.thoughtram.io/angular/2015/05/03/the-difference-between-annotations-and-decorators.html) by [Pascal Precht](https://twitter.com/PascalPrecht).

Probably the main difference between Annotations and Decorators (as described above) is just where the meta data is stored. Decorators are highly generic and can do just about whatever they want to the class, instance, function argument, etc ("target") they are decorating.

Annotations on the other hand add meta data that is used internally in the Angular framework. For class annotations (like `@Component` or `@View`) they go into `Class.annotations[new Component({...}), ...]` and for parameters they go into `Class.parameters[[new Annotation({...})]]` (nested array so you can have multiple annotations for a single param).

