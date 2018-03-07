# Language Models

A list of the language models implemented (or to be implemented) in this repository, with a few notes to easily identify them.

## Implemented

<table>
  <tr><th>Name</th><th>Description</th><th>Paper</th></tr>
  <tr>
    <td>Zaremba</td>
    <td>The most basic RNN language model: an embedding, an LSTM and softmax project to the vocabulary.</td>
    <td><a href="https://arxiv.org/abs/1409.2329">Recurrent Neural Network Regularization (Zaremba et al. 2014)</a></td>
  </tr>
  <tr>
    <td>Press&Wolf</td>
    <td>
     Improves on Zaremba in two ways:<br>
     <ol>
       <li><em>Weight tying (WT)</em>: the weights of the embedding (<em>U</em>) and the final linear layer (<em>V</em>) are the same. This allows us to train the embedding more; actually, in (untied) RNN LMs, <em>V</em> outperforms <em>U</em>.</li>
       <li><em>Projection regularization (PR)</em>: an additional <em>HxH</em> projection matrix <em>P</em> is placed before <em>V</em>.</li>
     </ol>
     Individually, both improve a few points; together, the improvement is much more significant (114 -> 100).
    </td>
    <td><a href="http://www.aclweb.org/anthology/E17-2025">Using the Output Embedding to Improve Language Models (Press and Wolf, 2017)</a></td>
  </tr>
</table>

## To implement

<table>
  <tr><th>Name</th><th>Description</th><th>Paper</th></tr>
  <tr>
    <td>Gal</td>
    <td> &nbsp;
    </td>
    <td><a href="http://papers.nips.cc/paper/6241-a-theoretically-grounded-application-of-dropout-in-recurrent-neural-networks.pdf">A theoretically grounded application of dropout in recurrent neural networks (Gal and Ghahramani, 2016)</a></td>
  </tr>
  <tr>
    <td>Inan</td>
    <td>
      A "framework", that argues that the traditional classification framework is not a good fit for LM and proposes two improvements:
      <ol>
        <li><em>Augmented loss (AL)</em>: augments KL with distances between words</li>
        <li><em>Weight tying (RE)</em>: as in Press&Wolf</li>
      </ol>
    </td>
    <td><a href="https://arxiv.org/abs/1611.01462">Tying Word Vectors and Word Classifiers: A Loss Framework for Language Modeling (Inan et al. 2017)</a></td>
  </tr>
  <tr>
    <td>Zilly</td>
    <td>
      Introduces <em>Recurrent Highway Networks (RHN)</em>.
    </td>
    <td><a href="https://arxiv.org/abs/1607.03474">Recurrent Highway Networks (Zilly et al. 2017)</a></td>
  </tr>
  <tr>
    <td>Melis</td>
    <td>&nbsp;
    </td>
    <td><a href="https://arxiv.org/abs/1707.05589">On the State of the Art of Evaluation in Neural Language Models (Melis et al. 2017)</a></td>
  </tr>
</table>