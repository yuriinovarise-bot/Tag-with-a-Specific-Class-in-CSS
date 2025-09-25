Tag with a Specific Class in CSS
Description

Sometimes multiple HTML tags share the same class, for example:

<h2 class="eee">Title</h2>
<p class="eee">text</p>


You can style all elements with that class:

.eee {
    color: red;
}


However, you may want to target a specific tag with a class.
In this case, write the tag name followed by the class name without a space:

h2.eee {
    color: red;
}
p.eee {
    color: green;
}


h2.eee selects all <h2> elements with class eee.

p.eee selects all <p> elements with class eee.

This allows you to style different tags differently while using the same class.

Tasks

Given multiple elements with class header:

Set all <h2> elements with class header to a font size of 40px.

Set all <h3> elements with class header to a font size of 30px.
