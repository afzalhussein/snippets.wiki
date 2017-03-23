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