# **TELLING**


# Code Review Checklist


<table>
  <tr>
   <td><strong>Complete</strong>
   </td>
   <td>Verify that the code implements the complete design
   </td>
  </tr>
  <tr>
   <td rowspan="4" ><strong>Code Formatting</strong>
   </td>
   <td>
<ul>

<li><strong>Python</strong>
    
Follow <a href="https://www.python.org/dev/peps/pep-0008/">PEP 8</a>
<ul>

<li>String quotes 
<ul>
 
<li>Single-quotes are easier to read and to type, but if a string contains single-quote characters then double-quotes are better
</li> 
</ul>

<li>String formatting 
<ul>
 
<li>Don’t use the old %s style string formatting
 
<li>Use the new .format() method</a>
</li> 
</ul>

<li>Double quotes for docstring

<li>Use 4 spaces per indentation and no tabs

<li>Avoid extraneous whitespace 
<ul>
 
<li>Correct: spam(ham[1], {eggs: 2})
 
<li>Wrong:spam( ham[ 1 ], { eggs: 2 } )
</li> 
</ul>

<li>Name 
<ul>
 
<li>Short but meaningful variable names
 
<li>Cannot start with number
 
<li>lower case for constant
 
<li>lower_case_with_underscores for variables and function
 
<li>CapitalizedWords for class
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
   </td>
  </tr>
  <tr>
   <td>
<ul>

<li><strong>HTML</strong>
<ul>
<li>Always declare document type

<li>Always declare document type

<li>Never skip the &lt;title> element

<li>Close All elements

<li>Always quote attribute values 
<ul>
 
<li>HTML allows attribute values without quotes, but quoted values are easier to read e.g. &lt;table class="striped">
</li> 
</ul>

<li>No spaces around equal signs

<li>Blank lines and indentation 
<ul>
 
<li>Blank lines to separate large or logical code blocks
 
<li>Use two spaces per indentation and no tabs
</li> 
</ul>

<li>Always Specify alt, width, and height for Images 
<ul>
 
<li>This attribute is important if the image for some reason cannot be displayed
</li> 
</ul>

<li>Name 
<ul>
 
<li>Use lowercase for element and attribute
</li> 
</ul>
</li> 
</ul>
   </td>
  </tr>
  <tr>
   <td>
<ul>

<li><strong>CSS</strong>
<ul>

<li>Use double quotes

<li>Use 2 spaces per indentation

<li>Name 
<ul>
 
<li>Lowercase with hyphens used for separation
</li> 
</ul>

<li>Declaration  
<ul>
 
<li>Spaces before <code>{</code> in rule declarations
 
<li>Spaces after : in property declarations
 
<li>One line per property declaration
</li> 
</ul>

<li>Use /* text */ for comment
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>
<ul>

<li><strong>JavaScript</strong>
<ul>
<li>Use 2 spaces per indentation 
<ul>
 
<li>Don’t use the old %s style string formatting
 
<li>Use the <a href="https://docs.python.org/2/library/stdtypes.html#str.format">new .format() method</a>
</li> 
</ul>

<li>Single quotes unless writing JSON

<li>Variable declarations 
<ul>
 
<li>One <code>var</code> statement must be used per variable assignment
</li> 
</ul>

<li>Name 
<ul>
 
<li>lowercase for all properties, functions, and methods
 
<li>CapitalizedWords for constructor functions
 
<li>UPPERCASE for constants
 
<li>Prefixed with “on” for event handlers and callback functions 
 
<li>Prefixed with “is” for boolean variables or methods returning boolean function
</li> 
</ul>
</li> 
</ul>


   </td>
  </tr>
  <tr>
   <td><strong>Non-Functional Requirement</strong>
   </td>
   <td>
<ul>

<li>Maintainability

<li>Reliability

<li>Extensibility

<li>Security

<li>Performance 

<li>Usability

<li>Reusability
</li>
</ul>
   </td>
  </tr>
</table>
