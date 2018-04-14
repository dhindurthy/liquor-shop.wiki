Below are the code snippets responsible for both adding a tag and removing the tag on a particular liquor:

Adding a tag:

			if(Ember.isPresent(tagName)){
				let liquor = this.get('store').peekRecord('liquor', liquorId);
				var id_new = Math.random().toString(30).substr(2, 7);
				let tag = this.get('store').createRecord('tag', {
					"id": id_new,
					"name":tagName
				});
				liquor.get('tags').pushObject(tag);
				tag.save().then(function () {
				  liquor.save();
				});
			}


Removing a tag:

			let liquor = this.get('store').peekRecord('liquor', liquorId);
			let tag = this.get('store').peekRecord('tag', tagId);
			liquor.get('tags').removeObject(tag);
			tag.get('liquors').removeObject(liquor);
			liquor.save();
			tag.save();