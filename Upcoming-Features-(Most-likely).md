# Upcoming Feature List
For the most part, I feel like this project is already most of the way done. There are a handful of features that I think would be nice to have. I will try to list ideas here so I can circle back on them as I go.

## Object to NameValueCollection Conversion and Accepting Objects (Implemented as of 12/11)
As part of my work with `UriTemplate`, I went through the mind-numbing pain of converting objects into, essentially, dictionaries of name/value pairs. That's great for URIs, but I would like to extend that functionality to any code accepting a `NameValueCollection`. You could use this to specify URL encoded data a little easier:

    RestClient client = new RestClient("http://localhost:8080");
    var response = client.Post("/api/customers")
        .WithUrlEncodedBody(new { CustomerId = 123, Name ="Joe's Pizza" })
        .Execute();

To make that code as reusable as possible, I would probably create an intermediate step that first converted that anonymous object into a `NameValueCollection`. Under the hood, I would just do the conversion automatically and then call the overload of `WithUrlEncodedBody` accepting a `NameValueCollection`.

Currently, `NameValueCollection`s are being used to build up headers, query strings, URL-encoded data and multi-part form data. I would provide overloads of all of these to support anonymous types.

## Home-grown Multi-part Form Data Parser (Implemented as of 12/16)
I am currently using another open source project to parse my `multipart/form-data` requests. First of all, most of the time, you will not be receiving these types of responses from a server, so, I don't want to complicate deployments by depending on another project to do this. Second, based on my research, I should be able to write this parser to do this fairly easily (with some extra care needed for `multipart/mixed` sections (whatever that's all about). Finally, the library I am using has some subtle bugs that can result in code that hangs if the body is malformed (yikes!).

## DNX Support