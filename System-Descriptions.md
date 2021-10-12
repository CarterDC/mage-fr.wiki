# GENERAL

ℹ Most of the time they're just glorified placeholders for a useful but lonely page number (these page numbers are real life savers though, don't discard them too quickly).<br>
<br>
* System Descriptions are usually displayed in editor fields, they are a way to present relevant gameplay information, that players are not allowed to overwrite (they've got their own 'display Description' to play with).<br>
          [[/images/sysDesc_01.png|classic sysDesc in attribute]]<br>
* They are displayed when editing most Traits, sending them to the chat, or in Journal Entries if you got the relevant Compendium.
* Their main purpose is to provide GameMasters with a clean and useful template to write their own descriptions (usually according to the rulebook).<br>
* As the system is meant to be respectful of the [Dark Pack](https://www.worldofdarkness.com/dark-pack), these descriptions are written by yours truly, and, most of the time very generic (one description for all attributes, one for all talents, etc..).<br>
<br>
ℹ The reason why these descriptions are the way they are is a bit complicated and partly involves why actors have some innate Traits like attributes and spehres when some other Traits are Items (abilities, backgrounds etc..). So I won't go into much detail about the why and will instead focus on the how.<br>
[right configuration](../wiki/Compendium-management#trait-descriptions)
<br>

* In a standalone configuration, the system creates system descriptions from the localization file pushed into an html template, using tags and css rules in order to display nicely.<br>
* When a Compendium is present with the [right configuration](../wiki/Compendium-management#trait-descriptions), systemDescriptions are extracted from the relevant JournalEntry.<br>
* Theses templates are here for your convenience, but feel free to do something else entirely if you so choose (it's even stipulated in the 5th point of the default description if I'm not mistaken).<br>

# BASIC
          [[/images/sysDesc_03.png|default System Description]]<br>
* The default system description that plagues most new items, demonstrates pretty well the different html elements that compose a full description.<br>
* You're however free to only use parts of it, none of it, or to add your own elements with your own styles/rules.<br>
* Theses should be edited in HTML mode in order not to screw with the template. It's quite easy to copy paste something right outside the element you targeted.<br>
```html
<div class="m20e systemDescription">
    <div class="descHeader">
      <div class="book">Book</div>
      <div class="page">Page</div>
    </div>
    <div class="descTitle">Default Description</div>
    <div class="descContent">
      <p>Template to be edited preferably in HTML mode.</p>
    </div>
    <div class="level-description">
      <div class="bullets">●</div>
      <div class="title">Title 1:</div>
      Description can be displayed on multiple lines if it's too long.
    </div>
    <div class="descFooter">
        <p><strong>Note:</strong> Page footer</p>
    </div>
</div>
```
* You can have multiple blocs of each class if you want to, usually multiple 'level-description', but there's no rule.<br>
* Each class enforces a specific set of rules in the main .css file. If you disagree with some of theses rules, I welcome your suggestions rather than some sneaky override in your own module. But you're still free to override ahead anyway.<br>

# ADVANCED

* Since the system only extracts the first systemDescription element from a Journal Entry, you can have multiple blocks an a pretty heavy JE, but only display the part you decide to put in first.<br>
ℹ Also the system implements it's own 'navigation' since anchors don't natively work in Foundry-VTT within a single JournalEntry. This allows for a main systemDescription that acts as a summary with links to a later and longer anchor within the same JE (see spheres journals in mage-fr modules).<br>
* Theses 'link' work within a Journal but also enable opening the right JE at the correct anchor from within an attribute or sphere sheet. They however don't allow cross journal nor cross compendium navigation.<br>
* They're implemented as follows :<br>
`<span class="auto-link" data-link="#1-1">Perception spatiale immédiate</span>`
Any span element with class "auto-link" will be searched for a link property in it's dataset. This value must be prefixed with a `#` since it's meant to refer to an 'id' attribute (that's basic css selector).<br>
* Then all you need is any element wih a matching id. In the case of the spheres effects I chose to use numbers, but it doesn't have to be.<br>
          [[/images/sysDesc_04.png|auto-link in sphere desc]]<br>