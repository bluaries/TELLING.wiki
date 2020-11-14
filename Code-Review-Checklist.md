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
 
<li>Use the new .format() method</a>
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
   </td>
  </tr>
  <tr>
   <td><strong>Non-Functional Requirement</strong>
   </td>
   <td>
<ul>

<li><strong>Maintainability</strong>
<ul>
<li>The application should require the least amount of effort to support in near future
<li>It should be easy to identify and fix a defect
</ul>

<li><strong>Reliability</strong>
<ul>
<li>Code should be self-explanatory
<li>Get a feel of story reading, while going through the code 
<li>Use appropriate name for variables, functions and classes
<li>If you are taking more time to understand the code, then either code needs refactoring
</ul>

<li><strong>Extensibility</strong>
<ul>
<li>Easy to add enhancements with minimal changes to the existing code 
<li>One component should be easily replaceable by a better component
</ul>

<li><strong>Security</strong>
<ul>
<li>Authentication, authorization, input data validation against security threats such as <a href="http://www.w3schools.com/sql/sql_injection.asp">SQL injections</a> and <a href="https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)">Cross Site Scripting</a> (XSS), encrypting the sensitive data (passwords, credit card information etc.)
</ul>

<li><strong>Performance</strong> 
<ul>
<li>Use a data type that best suits the needs such as StringBuilder, generic collection classes 
<li>Lazy loading, asynchronous and parallel processing
<li>Caching and session/application data
</ul>

<li><strong>Usability</strong>
<ul>
<li>Put yourself in the shoes of a end-user and ascertain, if the user interface/API is easy to understand and use 
<li>If you are not convinced with the user interface design, then start discussing your ideas with the business analyst
</ul>

<li><strong>Reusability</strong> 
<ul>
<li>Do not Repeat Yourself The same code should not be repeated more than twice 
<li>Consider reusable services, functions and components
<li>Consider generic functions and classes
</u>