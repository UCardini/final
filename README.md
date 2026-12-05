# Final

`2026-12-04`
## Final additions that are needed:
* Add CTA, or more interesting homepage content. 
* Replace the buttons saying "Learn More" with something a bit more interesting, or providing a better reason for the user to want to learn more.
* Fix styling issues like: top border in the footer being like basically invisible (*just caught this*) 
* Fix border and shadows around main. 
* Fix padding inconsistencies if any. 
* Don't really like the header nav, I don't know what I could replace it with but... I can look around.
* Content frams need a little bit of work.
* Need to add "see more" button onto the photos and next arrows for cycling images. (*curious how this will be done*)
* Include more emphasis within the body paragraphs. It looks boring because it's monotone.
* Do exploratory work finding out the ways in which the centered content frames are made. 
* About me could include an image, or, well, something... books, movies. Homelabbing, ANYTHING... RELIVANT...
* Could fix zoom to fit screen instead of spacing out all weird, Don't know how to scale fonts or things like that but, Could figure out. 


## Summary of changes:
FP_CT1 and FP_CT4, have been closed and all that remains is FP_CT2 (making the homepage entice the user into exploring further), and FP_CT3 (adding images or call to actions that help drive traffic into other pages)

These both go hand in hand.

The styling looks great, I found a color pallet that I really like and that looks really nice. I really like lightmode colors that are easy on the eyes even in the dark and I think I was able to accomplish that. I changed the font to sans serif even though im still not sure what detail font is I do think the font looks much better.

Added content for the about page.

I added lightbox.js and gallery.css has the new lightbox styles.

### Feedback from Professor Berning:
* [x] `FP_CT1`: You are missing content on the about page. At this stage, the final should be pretty much complete with just some tweaks to make.
* [ ] `FP_CT2`: You are also using the detail font and the homepage is bland and boring. The homepage is supposed to make me want to navigate further in the site and right now, this doesn't do that.
* [ ] `FP_CT3`: I would add some images and or a CTA to encourage folks to navigate into the site.
* [x] `FP_CT4`: For the SeniorDesign page, I would add a Lightbox so I can view the larger versions of the images.

### How I plan on addressing these issues:


`FP_CT1` -- should be easy to address this critique and close this
* The missing content is an easy fix just filling the content 

`FP_CT2` -- a little more involved, (I'm not creative)
* Speculating on how I could make it more interesting, 

    * No idea what the detail font is I need to figure this out.

    * I will be trying to find some new color pallet, I was thinking making accent coloring orange, and maybe playing with blue and green

    * spice things up a little bit, fill some of the white space and include like textures maybe, I think it would be more nice to be paperlike or introduce some noise and having things that need to draw attention be higher precision and less noise. 
        * https://forum.squarespace.com/topic/242826-put-grain-filter-over-coloured-background/
        ```css
        section[data-section-id="SECTION_ID"] {
          position: relative;
          overflow: hidden;
        }

        section[data-section-id="SECTION_ID"]::before {
          content: "";
          position: absolute;
          inset: 0;
          background-image: url("YOUR_NOISE_IMAGE_URL");
          background-repeat: repeat;
          opacity: 0.06;
          pointer-events: none;
          z-index: 1;
        }

        section[data-section-id="SECTION_ID"] > * {
          position: relative;
          z-index: 2;
        }
        ```

        I have the grain file as `OrangeGrain.png`, it adds some nice color and it suprisingly does a job directing your eyes to the content frame.
        I would say more so than it just being two different shades.



`FP_CT3` -- Could be difficult to do because I would like it to still look professional.
* Speculating on how I could give a Call to action.

    * I could do a more elaborate home page detailing what steganography is and prompt the user 'If this interests you; check out my Senior-Design project.'

    * I could include a side by side comparison aswell; Like and exaggerated display of what encoded LSB - steganography looks like when it's it's not masked well.

`FP_CT4` -- Light boxes are a fairly simple addition, I need to find a way that makes it look good. Maybe with a dedicated viewer to navigate to the other examples without having to close out ideally.







***

Final Project

`2026-11-23`

> I am happy with the project progress so far.
> Some things I would like to work on though would be including better buttons.
> More interactive options Like displaying half of the source images and then letting the user show more, (I made a comment addressing this.)
> I would like to fix the css generally speaking. It does look very professional and clean thusfar it really only needs basic housekeeping things like the margins and padding. I would also like to include more images and be more thourough on my Smart floortile project.
> Mostly needed content everything else should come easier as more added.

*** 

## What Your Rough Draft Should Include:

* [x] At least 4 HTML pages with working navigation links
* [x] Real content (headings, paragraphs, images, etc.) not placeholder text
* [x] CSS layout using Grid or Flex
* [x] Some styling with colors, fonts, or backgrounds completed
* [x] Test everything: links should work and pages should load properly

*** 

### Senior Design project Content: 
[Senior Design Github link](https://github.com/UCardini/Senior-Design)

I will just explain how the experiment is being ran rather than providing verbose docs.

### Explain D0 pipeline

* C1: image prep
    Include bossbase images as examples; we should include like 4, then give optional inclusion of more than that
    talk about how the conversion is made and why it was  
    > `./images/1823.png`
    > `./images/3202.png`
    > `./images/4574.png`
    > `./images/4708.png`
    > `./images/5266.png`
    > `./images/6492.png`
    > `./images/777.png`
    > `./images/7986.png`
    > `./images/8606.png`
    > `./images/9371.png`

* C2: embedding data 
* C3: detection
* C4: comparison
    What we're comparing

*** 

### Remove ALGORITHMIC TRADING BOT project. (not completed in time)
[https://github.com/UCardini/UI1/tree/main/project01](https://github.com/UCardini/UI1/tree/main/project01)
[https://project01-two-delta.vercel.app/](https://project01-two-delta.vercel.app/)

* We will remove the algo trading bot project and as a standin I will be adding a different project from one of my classes.
* I will add the project that I did for User Interface 01.

**ADD** project source, docs, images, link to hosted site. Need to include deliverables for the assignment too.


#### The project is to design a mock-up of an interactive user interface for a physical object to make it digital and smart.
#### This mus be using `Svelte` and `Javascript`
> 
> These are the requirements:
> 
> * Digital: we will assume that this object will integrate a digital display and digital controls.
> * Smart: we will assume that this object will integrate capabilities to sense its usage or environment, and provide features that support to its user.
> * Mock-up:  We will not be physically constructing these smart objects.  But a digital mock-up on a computer screen will allow you to showcase its features and simulate its use and behavior, to guide an envisioned eventually development plan on a real object.   
> * Object choice:  In past years students did objects such as showers, mirrors, water bottles, bikes, windows, belt, chair, .... 
> 
> * The only requirement in choosing your object is that the interactive controls and display cannot be just on one flat surface.  For example, a 'smart desk' interface that includes the desk surface, needs to also incorporate some interface elements on the sides, drawers, etc.


***

>`2026-11-09`
>
>So far I like the way it's looking.
>I have an image in my head of what I would like this to look like but currently I don't know what tools and that are required to get everything in that form.
>I do think that some of the things I would liek to include or add are out of scope for the purposes of the class.
>I'm on the fence about including images although I should probably anticipate using images for the documentation sections.
>There is a lot of work todo in completing the projects that this project depends on.
>I don't very much like the learn more buttons (currently seeking alternatives)

***

### HOME 
* [x] Introduce myself and the pages user can visit.
* [x] Includes breif information Senior Design Project.
* [x] Includes breif information about some other project.

***

### ABOUT
*My name is Carter Smith, I am currently on my Senior year studying Computer Science at the University of Cinncinnati. (something like so)*

* [x] Create an up to date RESUME (will need to have up to date resume to complete + will probably have the addition of pdf embed or something like that regardless)
* [x] Further introduce myself

* [x] Include work experiance
* [x] Include academic experiance
* [x] Introduce contact information and make resume available

***

## Projects
### SENIOR DESIGN PROJECT
*Need to gather and complete relivant materials before including here. (not all the way up to date)*

* [x] Give project timeline 
* [x] Give information about project

### ALGORITHMIC TRADING BOT 
*Not published yet, need to complete documentation*

* [x] Further Introduce project 
* [x] Include project documentations
