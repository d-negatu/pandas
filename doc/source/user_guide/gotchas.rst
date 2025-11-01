.. _gotchas:
{{ header }}

*********
Frequently Asked Questions (FAQ)
*********

.. _df-memory-usage:

DataFrame memory usage
======================

The memory usage of a :class:`DataFrame` (including the index) is shown when calling
the :meth:`~DataFrame.info`. A configuration option, ``display.memory_usage``
(see :ref:`the list of options <options.available>`), specifies if the
:class:`DataFrame` memory usage will be displayed when invoking the :meth:`~DataFrame.info`
method.

For example, the memory usage of the :class:`DataFrame` below is shown
when calling :meth:`~DataFrame.info`:

.. ipython:: python

    dtypes = [
        "int64",
        "float64",
        "datetime64[ns]",
        "timedelta64[ns]",
        "complex128",
        "object",
        "bool",
    ]
    n = 5000
    data = {t: np.random.randint(100, size=n).astype(t) for t in dtypes}
    df = pd.DataFrame(data)
    df["categorical"] = df["object"].astype("category")
    df.info()

The ``+`` symbol indicates that the true memory usage could be higher, because
pandas does not count the memory used by values in columns with
``dtype=object``.

Passing ``memory_usage='deep'`` will enable a more accurate memory usage report,
accounting for the full usage of the contained objects. This is optional
as it can be expensive to do this deeper introspection.

.. ipython:: python

   df.info(memory_usage="deep")

By default the display option is set to ``True`` but can be explicitly
overridden by passing the ``memory_usage`` argument when invoking :meth:`~DataFrame.info`.

The memory usage of each column can be found by calling the
:meth:`~DataFrame.memory_usage` method. This method returns a Series with
the memory usage of each column:

.. ipython:: python

    df.memory_usage(deep=True)

.. _gotchas-nested-data:

Caveats of storing lists inside DataFrames/Series
==================================================

Storing lists, tuples, or other nested data structures inside a :class:`DataFrame`
or :class:`Series` should generally be avoided. While pandas supports object dtype
for such data, it comes with significant drawbacks:

**Performance**: Operations on object columns containing lists are much slower
than vectorized operations on numeric or simple data types.

**Memory usage**: Storing nested structures can consume significantly more memory
than simpler data types.

**Compatibility**: Many pandas operations are optimized for simple data types and
may not work efficiently or as expected with nested data.

If you have data that seems to naturally fit into nested structures, consider
flattening or restructuring it instead.

**Example: The Problem**

Here's an example showing why storing lists in DataFrames is problematic:

.. ipython:: python

    # DON'T do this
    df = pd.DataFrame({
        'A': [[1, 2, 3], [4, 5, 6], [7, 8, 9]],
        'B': [[10, 20], [30, 40], [50, 60]]
    })
    df

Operations on this DataFrame can be slow and memory-inefficient:

.. ipython:: python

    # This is slow
    df['A'].apply(sum)

**Better alternatives**

Instead of storing nested data, consider one of these approaches:

1. **Flatten your data**: If you're reading structured data, flatten it into
   separate columns or rows.

.. ipython:: python

    # DO this instead - use separate rows
    df_flat = pd.DataFrame({
        'group': [0, 0, 0, 1, 1, 1, 2, 2, 2],
        'value': [1, 2, 3, 4, 5, 6, 7, 8, 9]
    })
    df_flat

2. **Use MultiIndex**: For hierarchical data, use a :class:`MultiIndex`:

.. ipython:: python

    # MultiIndex approach
    df_multi = df_flat.set_index('group')
    df_multi

3. **Keep as Python lists**: If you really need nested data, store it outside
   a DataFrame:

.. ipython:: python

    # Keep lists separate from DataFrame
    data = {
        'A': [1, 2, 3],
        'B': [4, 5, 6]
    }
    nested = {
        'list_A': [[1, 2], [3, 4], [5, 6]],
        'list_B': [[7, 8], [9, 10], [11, 12]]
    }
    # Use DataFrame for structured data, Python dict for nested data

4. **Use ``pd.explode()``**: If you have a column with list-like entries,
   use :meth:`~DataFrame.explode` to flatten them:

.. ipython:: python

    # Starting with nested data
    df_nested = pd.DataFrame({
        'group': ['A', 'B', 'C'],
        'values': [[1, 2, 3], [4, 5], [6, 7, 8, 9]]
    })
    print("Original:")
    print(df_nested)
    print("\nExploded:")
    df_nested.explode('values')

When to use nested data
-----------------------

There are rare cases where storing nested data makes sense:

- You're storing pre-computed results that are expensive to compute
- You're working with complex scientific data that naturally has nested structure
- You need to maintain nested structures for serialization purposes

In these cases, be aware of the performance implications and consider
using specialized libraries like ``xarray`` for multi-dimensional data.

Missing value representation
============================

For float data, pandas uses ``np.nan`` to represent missing data. However,
this is not the case for integer data, which does not have a standard
"NA" representation in NumPy.

Currently, pandas uses one of two methods:

1. When converting to a float array (see :ref:`the gotchas on using if/or and
   if/and <gotchas-gotchas.truth-value>`)

2. When converting to an object array, pandas uses ``np.nan``

However, R ``NA`` semantics are now available by using masked NumPy types such as :class:`Int64Dtype`
or PyArrow types (:class:`ArrowDtype`).

Differences with NumPy
======================

For :class:`Series` and :class:`DataFrame` objects, :meth:`~DataFrame.var` normalizes by
``N-1`` to produce `unbiased estimates of the population variance <https://en.wikipedia.org/wiki/Variance>`__, while NumPy's
:meth:`numpy.var` normalizes by N, which measures the variance of the sample. Note that
:meth:`~DataFrame.cov` normalizes by ``N-1`` in both pandas and NumPy.

.. _gotchas.thread-safety:

Thread-safety
=============

pandas is not 100% thread safe. The known issues relate to
the :meth:`~DataFrame.copy` method. If you are doing a lot of copying of
:class:`DataFrame` objects shared among threads, we recommend holding locks inside
the threads where the data copying occurs.

See `this link <https://github.com/pandas-dev/pandas/issues/13146>`__
for more information.

Byte-ordering issues
====================

Occasionally you may have to deal with data that were created on a machine with
a different byte order than the one on which you are running Python. A common
symptom of this issue is an error like::

    Traceback (most recent call last):
        ...
    ValueError: Big-endian buffer not supported on little-endian compiler

To deal
with this issue you should convert the underlying NumPy array to the native
system byte order *before* passing it to :class:`Series` or :class:`DataFrame`
constructors using something similar to the following:

.. ipython:: python

   x = np.array(list(range(10)), ">i4")  # big endian
   newx = x.byteswap().view(x.dtype.newbyteorder())  # force native byteorder
   s = pd.Series(newx)

See `the NumPy documentation on byte order <https://numpy.org/doc/stable/reference/arrays.dtypes.html#arrays.dtypes.byteorder>`__ for more details.
