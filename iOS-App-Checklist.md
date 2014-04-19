## Must Have For 1.0

### An easily accessible action to send the developer feedback 

Could be as simple as an email compose window and/or a link to your website contact form. Make it easy for the users to give you feedback!

### An easily accessible action to post an app review

Not talking about those alerts that get in people's way but more subtle buttons that help suggest.

~~~~objc
- (IBAction)postAReviewAction:(id)sender
{
    [[UIApplication sharedApplication] openURL:[NSURL URLWithString:@"itms-apps://itunes.apple.com/app/idXXXXXXXXX"]];
}
~~~~

### Some basic analytics

No need to go overboard, but enough to know how many users you have and what they are doing.

### Crash log catcher

Something to capture and send back crash logs. Don't rely on the iTunes Connect stuff.

### iTunes Connect Log capture

No matter if selling the app, you should make sure to set up something (AppFigures, AppViz) to capture the iTunes logs -- they don't hang around forever.

### An about view with version info

Build version and number at a minimum. It's really nice when the repo hash is in there too (more so for private betas). Also be sure to list any open source packages you are using.

### An app icon

### A website

Website should have basic info, screenshots, form to contact developer, developer email/twitter handle, link to app store, analytics itself.

### A way to interact with your users

This could be as simple as push notifications to a more robust news system.

## Things to think about for 1.1 and beyond

### Keep an accurate CHANGELOG and RELEASE NOTES

### Localization

### Accessibility

### Add Testing

If you haven't started, add some unit tests, add some integration tests

### Setup Automated Testing on a CI system

### Setup Automated Deployment on a CI system

### Test the app in Instruments

### Setup up integration points to work with other apps.

### Create a Media Kit

### Improve the Website

### Setup community tools (Twitter, Forums) to interact with your users

## Related Resources:

* [Mac app checklist, Peter Hosey](http://web.archive.org/web/20130712040107/http://boredzo.org/blog/archives/2007-03-18/mac-app-checklist)