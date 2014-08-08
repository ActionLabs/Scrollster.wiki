
    {
    assets: {
      'background1': {
        type: 'image', // Kind of object to add to the project
        zIndex: 0, // Layering. Lower numbers are behind larger numbers. Those with the same number are on the same layer.
        size: [100%, 100%],
        addAt: {
          scrollPosition: 1000, // When in the course of scrolling that we first see this element.
          location: [0, 0] // Where the element should appear
        },
        removeAt: {
          scrollPosition: 1500, // When in the course of scrolling we should remove the element entirely
                                //   Elements that are not removed will remain indefinately.
        }
      },
      'CompanyName': {
        type: 'html',
        content: '<h1>Famo.us</h1>',
        zIndex: 100,
        size: [25%, 25%],
        addAt: {
          scrollPosition: 0,
          location: [.5, .5]
        }
      }
    },    

    actions: [
      {
        trigger: 100,
        end: 500,
        asset: 'CompanyName',
        action: {
          actionName: 'moveTo',
          destination: [.5, 0]
        }
      },
      {
        trigger: 750,
        end: 1000,
        asset: 'CompanyName',
        action: {
          actionName: 'rotateX'
          range: 180
        }
      },
      {
        trigger: 1000,
        end: 1250,
        asset: 'background1',
        action: {
          actionName: 'fadeIn',
          endingAlpha: '0.9',
          transition: 'easeIn'
        }
      }
    ]
    }