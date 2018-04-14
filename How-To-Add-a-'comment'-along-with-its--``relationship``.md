Below is the code responsible for adding the comment when you visit a specific liquor item.

                   submitComment: function(id/**is the id of the liquor**/){
			var message = this.get('message');//Contains the comment
			if(Ember.isPresent(message)){
				let liquor = this.get('store').peekRecord('liquor', id);
				var id_new = Math.random().toString(30).substr(2, 7);
				let comment = this.get('store').createRecord('comment', {
					"id": id_new,
					"message": message
				});
				liquor.get('comments').pushObject(comment);
				comment.save().then(function () {
					liquor.save();
				});
			}
			this.set('message','');
		   }