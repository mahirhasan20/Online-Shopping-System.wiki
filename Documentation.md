[Documentation.png](https://github.com/mahirhasan20/Online-Shopping-System/blob/master/Documentation.png)


In this way, we will do our code documentation in our project.


def maximumElement(a,b,c):

    """
    Finding the maximum number from passing three integer numbers.

    Args:
        a (integer): any integer number.
        b (integer): any integer number.
        c (integer): any integer number.

    Returns:
        integer: highest number from those three numbers.

    """
    if a>b:
        if a>c:
            return a
        else:
            return c
    elif b>c:
        return b
    else:
        return c