# practical2_CT11_wt
contains web technology practical 2
<html>
    <head><title>rotaract form</title></head>
    <body>
        <h2 style="color: cadetblue;">ROTARACT FORM</h2>
        <form action="/rotaract.php">
            <fieldset>
                <legend >Personal Details</legend>
            <label for="Rnum">Registration no:</label><br>
            <input type="number" id="Rnum" name="Rnum" ><br>
            <label for="Name">Name:</label><br>
            <input type="text" id="Name" name="Name"><br>
            <label for="semester">semester:</label><br>
            <input type="number" id="semester" name="semester"><br>
            </fieldset>
            <label for="Domain"><h3 style="color: rebeccapurple;">Choose a Domain:</h3></label>
            <select id="Domain" name="Domain" size="3" multiple>
                <option value="Technical">Technical</option>
                <option value="Design">Design</option>
                <option value="Photography">Photography</option>
                <option value="Sports">Sports</option>
                <option value="Cultural">Cultural</option>
                </select><br>
                <textarea name="comment" rows="5" cols="30">Any experience in the domain you have chosen</textarea>
                <button type="submit">Submit</button>
           
    </body>

</html>
