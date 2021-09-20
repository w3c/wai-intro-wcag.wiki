# Persona Names for What's New in WCAG 2.1 and 2.2

On this page:
* Background
* Proposed Roles

<hr/>

## Background

* [Purpose and Parameters (some "Requirements Analysis")](https://www.w3.org/WAI/GL/wiki/Persona_Quotes_for_2.1_Understanding_Documents#Purpose.2C_Parameters.2C_Format.2C_Examples])
* Some of the SCs relate to personas that we already have in [Stories of Web Users](https://www.w3.org/WAI/people-use-web/user-stories/). Some do not.
* If a relevant persona exists in [Stories](https://www.w3.org/WAI/people-use-web/user-stories/), it would be good to link to it.
* We might create additional personas in the future. It would be better not to change names later. Therefore, if we do not have a relevant persona in [Stories](https://www.w3.org/WAI/people-use-web/user-stories/), it would be better not to use a name at all.
* It's a bit awkward to use names for some and not for others. (e.g., [Persona name / no name](https://github.com/w3c/wai-intro-wcag/issues/7))

## Proposal
**Use roles not names.**

* Where we don't have an existing persona, change "person" to a role. For example:

change:
> Person with limited movement in fingers:<br/>
> Problem: "I can't move my fingers like that. I need another way to zoom in the map."

to:
> Delivery driver with limited movement in fingers:<br/>
> Problem: "I can't move my fingers like that. I need another way to zoom in the map."

* Where we have an existing persona, delete the name and start with the role. For example:

change:
> Yun, retiree with low contrast sensitivity:

to:
> Retiree with low contrast sensitivity:

Pro: All will be consistent.

Pro: Role is probably more humanizing/relate-able than just a name in this case where we're using just a short bit with limited context (versus personas used throughout a design project).

Con: Roles might change later when we work on all personas big picture and make sure we have good coverage of different roles, regional names, sexes, etc.

### Other options:
* Take off all names and roles.<br/>Con: Boring. Less relate-able. Not persona-like.
* Add just names (not roles) for those we don't have.<br/>Con: Role is probably more humanizing/relate-able than just a name in this case where we're using just a short bit with limited context.<br/>Con: Roles might change later when we work on all personas big picture and make sure we have good coverage of different issues.
* Add names and roles for those we don't have.<br/>Con: Names would be one more thing to do now, and that might change later when we work on all personas big picture and make sure we have good coverage of different regional names, sexes, etc.

## Proposed Roles

We want to have a wide range of roles and situations. The table below helps manage that.

Notes:

* Use the same "persona" throughout this page where relevant. That is, if one persona can do multiple quotes, then don't create separate personas for those quotes.

* We do not want to overlap with the other roles in Stories of Web Users: online shopper, online student, reporter (below), accountant at insurance company (below), middle school student (below), retiree (below), supermarket assistant (below).

* Below currently adds: parent, teacher, artist, politician, school playground aid, comic, gamer

  <table border=1 cellpadding=7>
    <tr>
      <td valign=top><p>quote activity</p></td>
      <td valign=top><p>role</p></td>
      <td valign=top>&nbsp;</td>
    </tr>
    <tr>
      <td valign=top><p>any (tablet on wheelchair)</p></td>
      <td valign=top><p><b>Comic with cerebral palsy who uses a wheelchair:</b></p></td>
      <td valign=top><p>### 1.3.4 Orientation (Level AA) <br> Person who uses a wheelchair:<br> Problem: &quot;I can't rotate my tablet — it's attached to my wheelchair.&quot;<br> Works well: &quot;The application works whether I attach my tablet horizontally or vertically.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>many (typing address)</p></td>
      <td valign=top><p>supermarket assistant – existing story</p></td>
      <td valign=top><p>### 1.3.5 Identify Input Purpose (AA) <br> Luis, supermarket assistant with dyslexia and dyscalculia:<br> Problem: &quot;My address is so complicated. There's lots of numbers and long words. It's hard to type it all without making mistakes.&quot;<br> Works well: &quot;I love websites that can automatically fill it all in for me. Then I don't have to work so hard to get the numbers and spelling right.&quot;<br> Note: This works because the fields use autocomplete.</p></td>
    </tr>
    <tr>
      <td valign=top><p>many (website nav)</p></td>
      <td valign=top><p><b>Gamer with language processing disability:</b></p></td>
      <td valign=top><p>### 1.3.6 Identify Purpose (AAA) <br> Person with cognitive disability:<br> Problem and Works well: &quot;I have software that changes the words in the navigation into symbols. It works pretty good with some websites, and not at all with other websites.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>many (reading)</p></td>
      <td valign=top><p><b>Parent with low vision – 20/500:</b></p></td>
      <td valign=top><p>### 1.4.10 Reflow (AA) <br> Person with low vision:<br> Problem: &quot;It's nearly impossible to read text if I have to scroll right and left to read each line. It's disorienting and I lose my place. It makes it hard to understand what I'm reading.&quot;<br> Works well: &quot;I increase the text size 400% and it reflowed within the width of the window. I can read it easily without scrolling back and forth.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>many (order form)</p></td>
      <td valign=top><p>retiree – existing story</p></td>
      <td valign=top><p>### 1.4.11 Non-Text Contrast (AA) <br> Yun, retiree with low contrast sensitivity:<br> Problem: &quot;I couldn't use the &quot;Order Form&quot; — there were no text boxes. After a long call with customer service, I learned there were text box borders that were too light for me to see.<br> Works well: &quot;It's easy for me to see all the icons and buttons and everything — even in the sunlight.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>many (reading)</p></td>
      <td valign=top><p>student; retiree – existing stories</p></td>
      <td valign=top><p>### 1.4.12 Text Spacing (AA) <br> Preety, student with attention deficit hyperactivity disorder and dyslexia:<br> and Yun, retiree with low vision:<br> Problem: &quot;Most text is hard to read. It's so cluttered I can't keep my focus. Just increasing the space between lines makes all the difference. When I'm really tired, I also increase the space between words.&quot;<br> Works well: &quot;OK, I know I'm a bit of a geek, but I've perfected a user style sheet to make text spacing just right for me. It's a relief when websites work with my CSS.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>any (popup)</p></td>
      <td valign=top><p><b>Teacher with low vision who uses screen magnification software:</b></p></td>
      <td valign=top><p>### 1.4.13 Content on Hover or Focus (AA) <br> Person with low vision who uses screen magnification software:<br> Problem: &quot;I was moving my mouse around to track what I was looking at on a web page. It helps me keep focused. Then -boom- this little box popped up. It covered what I was trying to read and I couldn't get it to go away.&quot;<br> Works well: &quot;I hovered over a word and a box popped up with the definition, but it was mostly off the screen with my magnification. I moved my mouse pointer to the definition box and scrolled the magnified area over to the definition box and it stayed popped up so I could read it.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>mail app, spreadsheet</p></td>
      <td valign=top><p>reporter – existing story</p></td>
      <td valign=top><p>### 2.1.4 Character Key Shortcuts (A) <br> Alex, reporter with repetitive stress injury who uses voice recognition software:<br> Problem: &quot;When I was using my mail app with voice commands, it kept deleting the messages instead of opening them.&quot;<br> Note: There was a shortcut key for delete that was triggered by something he was saying, and no way to turn off the shortcut keys.<br> Works well: &quot;In my spreadsheet application, there's a setting to turn off or modify character key shortcuts.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>employee benefits</p></td>
      <td valign=top><p><b>School playground aide with cognitive disabilities:</b></p></td>
      <td valign=top><p>### 2.2.6 Timeouts (AAA) <br> Person with cognitive disabilities who takes frequent breaks when completing complex forms:<br> Problem: &quot;I was selecting my Employee Benefits and was comparing the different plans. When I went back to select the Health Plan, it had timed out and lost all the information I had already entered.&quot;<br> Works well: &quot;When I started the Employee Benefits app, it told me how many minutes I had to complete the forms.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>online tax app</p></td>
      <td valign=top><p><b>Artist with vestibular disorder:</b></p></td>
      <td valign=top><p>### 2.3.3 Animation from Interactions (AAA) <br> Person with vestibular disorder:<br> Problem: &quot;In the online tax app, as I move my mouse around or tab to different fields, this little bubble with the current balance follows me around the screen. Makes me dizzy and nauseous.&quot;<br> Works well: &quot;I was so glad there was an option to turn off animations.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>many (motion actuation)</p></td>
      <td valign=top><p><b>Comic with cerebral palsy who uses a wheelchair:</b></p></td>
      <td valign=top><p>### 2.4.1 Motion Actuation (A) <br> Person with cerebral palsy who uses a wheelchair: <br> Problem: &quot;I can't shake my phone; it's connected to my wheelchair. So there needs to be another way to activate that feature, like a button.&quot;<br> Problem: &quot;I have tremors, so I need to turn off motion activation — and then be able to do stuff without motion actuation.&quot;<br> Works well: &quot;My friend has this cool application that looks like a physical spin lock. She rotates the phone to turn to the combination. I can use the same application by typing the numbers directly.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>zoom map</p></td>
      <td valign=top><p><b>Comic with cerebral palsy who has limited movement in fingers:</</b></p></td>
      <td valign=top><p>### 2.5.1 Pointer Gestures (A) <br> Person with limited movement in fingers:<br> Problem: &quot;I can't move my fingers like that. I need another way to zoom in the map.&quot;<br> Works well: &quot;Good thing there are buttons to zoom in and out.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>mute, end call, web conferencing</p></td>
      <td valign=top><p><b>Politician with motor disabilities and low vision:</b></p></td>
      <td valign=top><p>### 2.5.2 Pointer Cancellation (A)<br> Person with motor disabilities and low vision:<br> Problem: &quot;I went to hit the &quot;Mute&quot; button and accidentally touched the &quot;End Call&quot; button instead. It hung up immediately.&quot;<br> Works well: &quot;In another web conferencing application, if I accidentally touch the &quot;End Call&quot; button, I can just slide my finger off the &quot;End Call&quot; button and it won't end the call.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>many (send button)</p></td>
      <td valign=top><p>reporter – existing story</p></td>
      <td valign=top><p>### 2.5.3 Label in Name (A) <br> Alex, reporter with repetitive stress injury who uses voice recognition software:<br> Problem: &quot;It understood most of my voice commands until I got to the Send button. I kept saying 'Send' and it didn't work.&quot;<br> Note: It was visually labelled 'send' but the 'name' in the code was 'submit'. It would have worked if the 'name' started with 'send'.</p></td>
    </tr>
    <tr>
      <td valign=top><p>many (small buttons, Cancel, Submit)</p></td>
      <td width=170 valign=top><p>retiree – existing story</p></td>
      <td valign=top><p>### 2.5.5 Target Size (AAA)<br> Yun, retiree with hand tremor (and big fingers):<br> Problem: &quot;The buttons are so small, I hit &quot;Cancel&quot; when going for &quot;Submit&quot;. Then I have to start all over again.&quot;<br> Works well: &quot;This website buttons are big enough that I don't hit the wrong button even when I'm riding on the bumpy bus.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>any</p></td>
      <td width=170 valign=top><p>reporter – existing story</p></td>
      <td valign=top><p>### 2.5.6 Concurrent Input Mechanisms (AAA) <br> Alex, reporter with repetitive stress injury (RSI):<br> Problem: &quot;When my RSI acts up, I switch back and forth a lot between keyboard, mouse, stylus, voice. This application doesn't let me use the stylus when I have a keyboard plugged in.&quot;</p></td>
    </tr>
    <tr>
      <td valign=top><p>scheduling conference call &amp; meetings</p></td>
      <td width=170 valign=top><p>accountant – existing story</p></td>
      <td valign=top><p>### 4.1.3 Status Messages (AA) <br> Ilya, who is blind and uses a screen reader:<br> Problem: &quot;I selected a class for the conference, but I can't tell if it got added to my schedule.&quot;<br> Works well: &quot;When I add a meeting to my calendar, I hear a confirmation.&quot;</p></td>
    </tr>
  </table>
