This guide will show you how to use symbols to create custom UIs that you can use inputs to other components or pages.

We'll hook up an external API to pull data into builder, and then allow users to select data from the API that they want to use as an input in their component or page.

Here is the end results:
ADD GIF OR VIDEO

## Creating the input Symbol

### Basic set-up

Add remote data source
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2Fb425154b9ed24d3a891d29074cb39e23)

Binding remote data to list of images
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2F8d41a52dedc344799cc5d6f5ea4c2c3b)

Repeat for each
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2Fe173ebd2a7fd46ecb20dd885177b06b9)

Sometimes you need to modify results, in this case we want `https` images instead of the `http` images being returned:
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2F7a3867036fc445f6ad83cd9471e5029d)

Adding a value input to save the results of the user choice
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2F9846ccfc1cb144a180aa634d0fa5a1ea)

Add click handler
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2Fd28ae8e0a27a4a758c4908c96c70950c)

Set state to event.target.src
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2F0929f9a9953940edb9bf5d5f69807a2e)

That's it, now we're ready to use the symbol in a new page.

### Adding the symbol as an input

Our page is going to be very simple, just some text and then an image that's bound to the image the user chooses from the symbol input UI:
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2Fbd8a3b42859e4e8bb12980d6b45a3a3f)

In the data tab, add a new field. We'll call it Custom:
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2F927ece2673e84516bbaa24c979ac5d27)

Click the "type" dropdown and select Custom, then add the id of the symbol you previously created (can get form the url of the page)
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2Fa667322a79664108b0e3c324c026c3bb)


Add a new binding on the image, use the dropdown to choose Image on the left and the Custom field you just created on the right:
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2Fb746ed45c2e241039abf0f4ef04f2031)
![]( https://cdn.builder.io/api/v1/image/assets%2F920a1a1d699d49c2994859ebc647fc8f%2F3a3b80a30f644fe598342b4e294f08de)

That's it, now you can choose an image in the input area on the left and it'll bind the result to the image on the page.