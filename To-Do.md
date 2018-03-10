baseline:
- [ ] attn decoder: cuda + minibatch capable
- [ ] cross-entropy loss
- [ ] gradient clipping
- [ ] learning rate decay by 0.5 after every 10 epochs + early stopping
- [ ] initialize decoder with mean encoder hidden instead of last (i vote try with and without)
- [ ] linear between embeds and hidden (personally I'd like to try this with and without to compare)
- [ ] maxibatches
- [ ] beam search (beam size=5)

not baseline:
- [ ] morph-tag data, bpe it

maybe:
- [ ] conditional gru for first decoder layer