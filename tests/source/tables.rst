:orphan:

Tables
======

.. table:: Numeric-looking cells

   ===== =====
   A     B
   ===== =====
   1.10  007
   1e3   0x1F
   ===== =====

.. list-table:: Example table
   :header-rows: 1

   * - Name
     - | Description
   * - Short
     - A much longer description
   * - Union
     - int | None
   * - ``example()``
     - **Important**
   * - Empty
     -
   * - Lines
     - | First **line**
       | See ``example()``
   * - Nested
     - | Before
       |   Indented
       |
       |
       | After
   * - Blank edges
     - |
       | Middle
       |
   * - List
     - * |
         | Second
       * |
   * - Empty block
     - |

       After.
   * - Two blank lines
     - |
       |

       After.
   * - Note
     - .. note::

          |

          * Alpha
          * Beta
   * - Sublist
     - * |

         * Nested
   * - Blank item
     - * |
       * Second
   * - Blank note
     - .. note::

          |

       After.
   * - Footnote
     - See [#note]_

       .. [#note] | First
                  | Second
   * - Paragraphs
     - First paragraph.

       Second paragraph.