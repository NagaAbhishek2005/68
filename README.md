let person={ name: "Abhishek", age: 24, city: "Pune" };
let result="";
for(let key in person){
    result += "<li>" + key + ": " + person[key] + "<li>";
}
document.getElementById("person").innerHTML=result;
