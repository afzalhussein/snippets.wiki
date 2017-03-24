Welcome to the snippets wiki!

Here we'd like to answer some common technical questions in Javascript

// Implement remove property
function removeProperty(obj, prop) {
  if(obj.hasOwnProperty(prop))
     return delete(obj[prop]);
  else return false;
}

removeProperty({'name':'Meme', 'id':1}, 'name');
// 100% otherwise just deleting property 50%
// also note tests should pass for return values as it's checking on tests basis.

// Implement a function to implement a function to accept date string and return yyyymmdd format
function formatDate(userDate) {
  // format from M/D/YYYY to YYYYMMDD
  var dt = new Date(userDate);
  
  return dt.getFullYear()+''+("0"+(dt.getMonth()+1)).slice(-2)+''+("0" + dt.getDate()).slice(-2);
}

console.log(formatDate("12/31/2014"));

// 100% date answer, two digit month and date, and 4 digit year in correct order


// Implement a function that would show alert with order when click is initiated on anchor <a> links. Also adding more links should work.
<html>
    <head>
        
       
    </head>
    <body>
        In my life, I used the following web search engines:<br/>
  <a href="//www.yahoo.com">Yahoo!</a><br/>
  <a href="//www.altavista.com">AltaVista</a><br/>
  <a href="//www.google.com">Google</a><br/>
  <a href="//www.google.com">Google</a><br/>
    
     <script>
(function(){
 
  var as = document.getElementsByTagName('a');
  for (var i = 0; i < as.length; i++) {
    (function(){
      var k=i;
      as[k].onclick = function(e) {
      alert(k);
      return false;
    }
      })();
      
      
  }
}

// The above does the trick but somehow it can't satisfy the testing engine which looks for sample case and case of four links.