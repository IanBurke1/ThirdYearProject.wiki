## Search Bar bug
I found a bug using the search bar. The search bar works when filtering the reviews but when I delete the text in the search bar it does not return the list of reviews. The initialiseItems() method doesn't seem to work. I think the ionViewDidLoad() method is overriding it. I have not figured out the bug yet.

## delete bug
When I delete a review, it is removed from the application but when I start up the app again, the review I had deleted is still in the list of reviews. It doesn't seem to permanently delete the object. I have not figured out the bug yet