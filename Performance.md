# Performance

How heavy is it?

## Memory profile

In a worst case scenario, a few dozens of MB at worst. The program never maintains a cache of stream data by default, so low memory usage is expected.

Symfony\Process once had this problem, where a string would hit it's 2GB memory limit. It was fixed and validated in [early Jan 2016](https://github.com/symfony/symfony/issues/17390). Crayon leverages Symfony for broader compat and it's storied history in production.

A thinner implementation without using Symfony might be desirable.