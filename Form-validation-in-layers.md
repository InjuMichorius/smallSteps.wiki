In this article, I would like to discuss what options we have as frontenders to implement form validation on the web.
Most web applications have forms to communicate data between customers and businesses. Frontend developers are always challenged by fancy designs, with complex validation rules while preserving a good user experience.

# HTML5 validation

To begin, we'll be looking at the default html validation options. What can we do to start making our forms more optimized? Most HTML validation options can be used by adding an attribute. For exmaple:
- **id** To connect the input element with a label
- **name** Connect multiple radio buttons with each others
- **placeholder** Tell the user what to fill in/give the user an example
- **title** Error message that shows when the user made a mistake
- **pattern** Give the user a format he/she needs to follow

Another way you can make a form more complete is by adding elements like:
- form
- legend
- fieldset
- label
- input

It is important to note, that the user has no idea what he/she needs to do. The only hint is the placeholder/label, which gives some indication of what to fill in. The title should tell the user what went wrong or what the requirements are, which is nice but too late. Make sure your users know what to do, so they don't make a mistake they didn't know exist. You could put a hint for the user to tell them :)

```HTML
<form action="/" method="POST" id="student" id="student">
    <fieldset>
    <legend>What is your name?</legend>
        <label for="studentName">Student name
            <input type="text" id="studentName" name="studentName" placeholder="John"
            title="Studentname must be at least 2 characters long and can not contain numbers or symbols."
            pattern="[A-zÀ-ž\- ]+" required>
        </label>
        <span">Studentname must be at least 2 characters long and can not contain numbers or symbols.</span>
    </fieldset>

    <fieldset>
    <legend>What is your student number?</legend>
        <label for="studentNumber">Student number
            <input type="text" id="studentNumber" name="studentNumber" placeholder="500804843"
            title="Student number must be 9 characters long." pattern="[0-9]{9}" required>
        </label>
        <span>Studentnumber can only be numbers and must be 9 numbers long</span>
    </fieldset>
    <input type="submit" form="student" value="Start surveys" id="submit">
</form>
```

Basicly, if you want to validate in HTML, your form needs to be semanticly correct

# CSS validation
# Sources
- Mahjoub, S. (2019, 26 december). Form Validation Made Easy - sharenowTech. Medium. https://medium.com/sharenowtech/form-validation-made-easy-eb9c0fafda1
- Koch, P. (2018, 11 april). Native form validation — part 1 - Samsung Internet Developers. Medium. https://medium.com/samsung-internet-dev/native-form-validation-part-1-bf8e35099f1d