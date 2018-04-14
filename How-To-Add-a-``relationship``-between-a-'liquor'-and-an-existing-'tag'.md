To add an existing tag to an existing liquor, below is the code snippet:

                        let liquor = this.get('store').peekRecord('liquor', liquorId);
			let tag = this.get('store').peekRecord('tag', tagId);

			liquor.get('tags').then(function(tags){
			 return tags.pushObject(tag);
			});
			liquor.save();

			tag.get('liquors').then(function(liquors){
			 return liquors.pushObject(liquor);
			});
			tag.save();