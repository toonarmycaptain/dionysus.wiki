## Codestyle

Conform to [PEP8](https://www.python.org/dev/peps/pep-0008/) as much as possible/sensible. 

As far as possible, keep to the 72, 79 character PEP8 guideline for docstrings and code respectively.

Breaking docstrings/code across lines where it hurts readability is not advised, although a hard limit of 100 characters is expected.  
For example if stdout `print(f"The minimum and maximum are: {minimum} and {maximum})"` can be a compliant one-liner by reducing variable names  to `mini` and `maxi` (to avoid the clearer shortening of `min` and `max` that would overwrite Python's built-in functions), then leave the line the way it is.  

Inline comments on their own line should respect the limit, but comments inline following code extend out to 120 characters, if necessary. Consideration should be given whether clarity would be retained by placing the comment on it's own line.  

Clear, well documented code is the goal. 

Use [type hints](https://docs.python.org/3/library/typing.html). This can be invaluable for avoiding/finding bugs!
