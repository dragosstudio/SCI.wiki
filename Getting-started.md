else if (response.body.result.items[i].enumEventInfoStatusSid == 747) {
                        pfCount = response.body.result.items[i].eventCount
                        pfLabel = EventInfoStatusSid[response.body.result.items[i].enumEventInfoStatusSid]
                        // let count = response.body.result.items[i].eventCount
                        // cy.wrap(count).as('statusPF')
                        // cy.wrap(EventInfoStatusSid[response.body.result.items[i].enumEventInfoStatusSid]).as('statusPFLabel'