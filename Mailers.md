There are many cases when it is useful to send emails from your application. Tourniquet provides an easy to use system for doing just that.

To create mailer, simple create a class similar to the one below:
```
public class MyMailer extends Mailer
{
  protected function create($options)
  {
    $this->html = true;
    $this->to = $options["users_email"];
    $this->from = "notifier@my_application.com";
    $this->subject = "New comments!";
    $this->message = "You have <b>" . $options["new_comments"] . "</b> new comments on your blog post!";
  }
}
```

Note that setting `$this->html` allows you to make use of HTML in your email's message.

To actually send the email, simply instantiate the mailer and call `send` on it:

```
Router::load_resource("mailers/my_mailer.php");
$options = array("users_email" => "example@example.com", "new_comments" => 5);
$mailer = new MyMailer($options);
$mailer->send();
```